<!-- markdownlint-disable -->

# Hardening Report: ariga--setup-atlas/v0.6

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ariga--setup-atlas/v0.6** was hardened automatically. 9 finding(s) were identified and resolved across 3 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Prepare Atlas Install' writes a value built from inputs.version (via INPUT_VERSION) to $GITHUB_OUTPUT with no `printf '%s' | tr -d '\n\r'` step first: `echo "version=$version" >> "$GITHUB_OUTPUT"`. A newline in the input lets an attacker add extra output entries.

Locations:

- `action.yml:33`

### github-env-injection (severity: high)

Step 'Install Atlas' writes ATLAS_BIN_DIR to $GITHUB_PATH with no newline strip: `echo "$ATLAS_BIN_DIR" >> "$GITHUB_PATH"`. ATLAS_BIN_DIR comes from steps.atlas-install.outputs.dir, which counts as untrusted under this check.

Locations:

- `action.yml:60`

### github-env-injection (severity: high)

Step 'Trim Token' writes a value derived from inputs.cloud-token (RAW, trimmed with xargs) to $GITHUB_OUTPUT without the required `printf '%s' | tr -d '\n\r'` step: `echo "trimmed=$TRIMMED" >> $GITHUB_OUTPUT`.

Locations:

- `action.yml:93`

### github-env-injection (severity: high)

Step 'Expose Grant' writes TOKEN (from steps.trim_token.outputs.trimmed, which comes from inputs.cloud-token) to $GITHUB_ENV without stripping newlines: `echo "ATLAS_TOKEN=$TOKEN" >> $GITHUB_ENV`. This allows environment variable injection.

Locations:

- `action.yml:116`

### script-injection (severity: high)

Rule (a): the Windows pwsh step puts expressions straight into the script: `$version = "${{ inputs.version }}"` and `if ("${{ inputs.flavor }}" -ne "") {`. Attacker-controlled input can break out of the string and run arbitrary PowerShell. Pass these through env: variables ($env:INPUT_VERSION) instead.

Locations:

- `action.yml:76`
- `action.yml:77`

### unsafe-shell (severity: high)

Step 'Install Atlas' pipes a remote script straight into a shell: `curl -sSf https://atlasgo.sh | CI=true sh -s -- -o "$ATLAS_BIN_DIR/atlas"`. Download the script to a file first (and ideally verify it) before running it.

Locations:

- `action.yml:59`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:76`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.flavor }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:77`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 85ff4d5..06bcc81 100644
--- a/action.yml
+++ b/action.yml
@@ -18,6 +18,23 @@ inputs:
 runs:
   using: "composite"
   steps:
     - name: Prepare Atlas Install
       id: atlas-install
       if: runner.os != 'Windows'
@@ -30,14 +47,15 @@ runs:
         if [ -n "$INPUT_FLAVOR" ]; then
           version="extended-$version"
         fi
-        echo "version=$version" >> "$GITHUB_OUTPUT"
+        safe_version=$(printf '%s' "$version" | tr -d '\n\r')
+        echo "version=$safe_version" >> "$GITHUB_OUTPUT"
         echo "dir=$HOME/.atlas-bin" >> "$GITHUB_OUTPUT"
         # Cache keys cannot contain commas, keep them to a safe character set.
         echo "key=atlas-bin-v1-$RUNNER_OS-$RUNNER_ARCH-${version//[^A-Za-z0-9._-]/_}-" >> "$GITHUB_OUTPUT"
     - name: Restore Atlas Binary
       id: atlas-bin-cache
       if: runner.os != 'Windows'
       uses: actions/cache/restore@0057852bfaa89a56745cba8c7296529d2fc39830 # v4
       with:
         path: ${{ steps.atlas-install.outputs.dir }}
         # Saved keys carry the installed build, so this never hits exactly and
@@ -56,8 +74,12 @@ runs:
         mkdir -p "$ATLAS_BIN_DIR"
         # The installer skips the download if the binary at the target path
         # (e.g. restored from the cache) already matches the requested version.
-        curl -sSf https://atlasgo.sh | CI=true sh -s -- -o "$ATLAS_BIN_DIR/atlas"
-        echo "$ATLAS_BIN_DIR" >> "$GITHUB_PATH"
+        INSTALL_SCRIPT="$(mktemp)"
+        curl -sSf https://atlasgo.sh -o "$INSTALL_SCRIPT"
+        CI=true sh "$INSTALL_SCRIPT" -o "$ATLAS_BIN_DIR/atlas"
+        rm -f "$INSTALL_SCRIPT"
+        safe_dir=$(printf '%s' "$ATLAS_BIN_DIR" | tr -d '\n\r')
+        echo "$safe_dir" >> "$GITHUB_PATH"
         # The exact build (e.g. v1.3.8-f6d4fcb-canary) names the cache entry.
         installed="$("$ATLAS_BIN_DIR/atlas" version | awk 'NR==1 {print $3}')"
         echo "installed=${installed//[^A-Za-z0-9._-]/_}" >> "$GITHUB_OUTPUT"
@@ -66,15 +88,18 @@ runs:
       if: >-
         runner.os != 'Windows' &&
         steps.atlas-bin-cache.outputs.cache-matched-key != format('{0}{1}', steps.atlas-install.outputs.key, steps.atlas-install-run.outputs.installed)
       uses: actions/cache/save@0057852bfaa89a56745cba8c7296529d2fc39830 # v4
       with:
         path: ${{ steps.atlas-install.outputs.dir }}
         key: ${{ steps.atlas-install.outputs.key }}${{ steps.atlas-install-run.outputs.installed }}
     - if: runner.os == 'Windows'
       shell: pwsh
+      env:
+        INPUT_VERSION: ${{ inputs.version }}
+        INPUT_FLAVOR: ${{ inputs.flavor }}
       run: |
-        $version = "${{ inputs.version }}"
-        if ("${{ inputs.flavor }}" -ne "") {
+        $version = "$env:INPUT_VERSION"
+        if ("$env:INPUT_FLAVOR" -ne "") {
           $version = "extended-$version"
         }
         $url = "https://atlasbinaries.com/atlas/atlas-windows-amd64-$version.exe"
@@ -90,10 +115,11 @@ runs:
         RAW: ${{ inputs.cloud-token }}
       run: |
         TRIMMED=$(echo "$RAW" | xargs)
-        echo "trimmed=$TRIMMED" >> $GITHUB_OUTPUT
+        TRIMMED=$(printf '%s' "$TRIMMED" | tr -d '\n\r')
+        echo "trimmed=$TRIMMED" >> "$GITHUB_OUTPUT"
     - name: Cache Atlas Grant
       if: steps.trim_token.outputs.trimmed != ''
       uses: actions/cache@0057852bfaa89a56745cba8c7296529d2fc39830 # v4
       with:
         # Cache only the grant files; the CLI's other state under ~/.atlas is not needed across runs.
         path: |
@@ -113,4 +139,6 @@ runs:
       shell: bash
       env:
         TOKEN: ${{ steps.trim_token.outputs.trimmed }}
-      run: echo "ATLAS_TOKEN=$TOKEN" >> $GITHUB_ENV
+      run: |
+        safe_token=$(printf '%s' "$TOKEN" | tr -d '\n\r')
+        echo "ATLAS_TOKEN=$safe_token" >> "$GITHUB_ENV"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection, unsafe-shell, static-inline-injection, prior-fix

**Notes:**

I fixed every finding in action.yml, making the same changes as the previous harden. I haven't run the action to test these changes.

- **Installer:** the `curl | sh` pipe is gone. The atlasgo.sh installer is now downloaded to a temp file with mktemp and then run as `CI=true sh "$INSTALL_SCRIPT" -o "$ATLAS_BIN_DIR/atlas"`. I dropped the `-s --` from the pipe form, so the installer still receives `-o` as its first argument. The script is not checked (no checksum or signature) before it runs.
- **Windows step:** inputs.version and inputs.flavor now reach the pwsh script through env: and are read as `$env:INPUT_VERSION` and `$env:INPUT_FLAVOR`.
- **Writes to output, env and path files:** newlines are now stripped with `printf '%s' | tr -d '\n\r'` before each write. That covers the version output, the `ATLAS_BIN_DIR` line added to `GITHUB_PATH`, the trimmed token output and `ATLAS_TOKEN` in `GITHUB_ENV`. I also added quotes around `$GITHUB_OUTPUT` and `$GITHUB_ENV` where they were missing.

I left upstream's token trim (`echo "$RAW" | xargs`) as it was.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

I fixed both github-env-injection findings in hardened/action/action.yml. I haven't run the action to test either change.

- **Bash step (Prepare Atlas Install):** the `dir` value built from $HOME is now passed through `printf '%s' | tr -d '\n\r'` before it goes into $GITHUB_OUTPUT. This is the same pattern the step already uses for `version`.
- **Windows pwsh step:** CR/LF characters are now removed from $targetPath (taken from $env:LocalAppData) with `-replace "[\r\n]", ""` before the path is added to $GITHUB_PATH.

For a normal path with no line breaks, both steps write exactly the same thing as before.

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In action.yml, the 'Prepare Atlas Install' step builds the cache key into a variable first. It then removes newlines and carriage returns with printf '%s' | tr -d '\n\r' before writing it to $GITHUB_OUTPUT, so RUNNER_OS and RUNNER_ARCH from the inherited env can't add extra output lines. The key format is the same as before. Nothing was run to test the change.

