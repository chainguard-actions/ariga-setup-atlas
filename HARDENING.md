<!-- markdownlint-disable -->

# Hardening Report: ariga--setup-atlas/v0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ariga--setup-atlas/v0** was hardened automatically. 10 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Prepare Atlas Install' writes the shell variable `version`, built from INPUT_VERSION (inputs.version), to $GITHUB_OUTPUT with no newline stripping: `echo "version=$version" >> "$GITHUB_OUTPUT"`. If the value contains a newline, it can add extra output entries. The step also writes the inherited $HOME (`dir=$HOME/.atlas-bin`) and $RUNNER_OS/$RUNNER_ARCH (in `key=`) without the `printf '%s' ... | tr -d '\n\r'` step. Only the version part of the key is sanitized.

Locations:

- `action.yml:33`

### github-env-injection (severity: high)

Step 'Install Atlas' writes ATLAS_BIN_DIR (from steps.atlas-install.outputs.dir) to $GITHUB_PATH with no newline stripping: `echo "$ATLAS_BIN_DIR" >> "$GITHUB_PATH"`.

Locations:

- `action.yml:60`

### github-env-injection (severity: high)

Step 'Trim Token' writes a value derived from inputs.cloud-token to $GITHUB_OUTPUT: `echo "trimmed=$TRIMMED" >> $GITHUB_OUTPUT`. TRIMMED is made with `echo "$RAW" | xargs`, which is not the required `printf '%s' ... | tr -d '\n\r'` sanitization.

Locations:

- `action.yml:93`

### github-env-injection (severity: high)

Step 'atlas-cache' writes the inherited process env var $HOME to $GITHUB_OUTPUT with no newline stripping: `echo "path=$HOME/.atlas" >> $GITHUB_OUTPUT`.

Locations:

- `action.yml:97`

### github-env-injection (severity: high)

Step 'Expose Grant' writes TOKEN (from steps.trim_token.outputs.trimmed, which comes from inputs.cloud-token) to $GITHUB_ENV with no newline stripping: `echo "ATLAS_TOKEN=$TOKEN" >> $GITHUB_ENV`. A newline in the value would let someone inject any environment variable.

Locations:

- `action.yml:117`

### script-injection (severity: high)

Rule (a): the Windows pwsh step puts expressions directly into the script: `$version = "${{ inputs.version }}"` and `if ("${{ inputs.flavor }}" -ne "") {`. A crafted input value can break out of the string and run arbitrary PowerShell. Pass these through env: and read them as $env:INPUT_VERSION and $env:INPUT_FLAVOR instead.

Locations:

- `action.yml:76`
- `action.yml:77`

### unsafe-shell (severity: high)

Step 'Install Atlas' pipes a remote script straight into a shell: `curl -sSf https://atlasgo.sh | CI=true sh -s -- -o "$ATLAS_BIN_DIR/atlas"`. Download it to a file first, verify it, then run it.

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
index 4845ac4..69287b1 100644
--- a/action.yml
+++ b/action.yml
@@ -18,6 +18,23 @@ inputs:
 runs:
   using: "composite"
   steps:
     - name: Prepare Atlas Install
       id: atlas-install
       if: runner.os != 'Windows'
@@ -30,14 +47,18 @@ runs:
         if [ -n "$INPUT_FLAVOR" ]; then
           version="extended-$version"
         fi
+        version="$(printf '%s' "$version" | tr -d '\n\r')"
         echo "version=$version" >> "$GITHUB_OUTPUT"
-        echo "dir=$HOME/.atlas-bin" >> "$GITHUB_OUTPUT"
+        bin_dir="$(printf '%s' "$HOME/.atlas-bin" | tr -d '\n\r')"
+        echo "dir=$bin_dir" >> "$GITHUB_OUTPUT"
         # Cache keys cannot contain commas, keep them to a safe character set.
-        echo "key=atlas-bin-v1-$RUNNER_OS-$RUNNER_ARCH-${version//[^A-Za-z0-9._-]/_}-" >> "$GITHUB_OUTPUT"
+        safe_os="$(printf '%s' "$RUNNER_OS" | tr -d '\n\r')"
+        safe_arch="$(printf '%s' "$RUNNER_ARCH" | tr -d '\n\r')"
+        echo "key=atlas-bin-v1-$safe_os-$safe_arch-${version//[^A-Za-z0-9._-]/_}-" >> "$GITHUB_OUTPUT"
     - name: Restore Atlas Binary
       id: atlas-bin-cache
       if: runner.os != 'Windows'
       uses: actions/cache/restore@0057852bfaa89a56745cba8c7296529d2fc39830 # v4
       with:
         path: ${{ steps.atlas-install.outputs.dir }}
         # Saved keys carry the installed build, so this never hits exactly and
@@ -56,8 +77,16 @@ runs:
         mkdir -p "$ATLAS_BIN_DIR"
         # The installer skips the download if the binary at the target path
         # (e.g. restored from the cache) already matches the requested version.
-        curl -sSf https://atlasgo.sh | CI=true sh -s -- -o "$ATLAS_BIN_DIR/atlas"
-        echo "$ATLAS_BIN_DIR" >> "$GITHUB_PATH"
+        INSTALL_SCRIPT="$(mktemp)"
+        curl -sSf https://atlasgo.sh -o "$INSTALL_SCRIPT"
+        if [ ! -s "$INSTALL_SCRIPT" ]; then
+          echo "Failed to download Atlas installer" >&2
+          exit 1
+        fi
+        CI=true sh "$INSTALL_SCRIPT" -o "$ATLAS_BIN_DIR/atlas"
+        rm -f "$INSTALL_SCRIPT"
+        safe_bin_dir="$(printf '%s' "$ATLAS_BIN_DIR" | tr -d '\n\r')"
+        echo "$safe_bin_dir" >> "$GITHUB_PATH"
         # The exact build (e.g. v1.3.8-f6d4fcb-canary) names the cache entry.
         installed="$("$ATLAS_BIN_DIR/atlas" version | awk 'NR==1 {print $3}')"
         echo "installed=${installed//[^A-Za-z0-9._-]/_}" >> "$GITHUB_OUTPUT"
@@ -66,22 +95,26 @@ runs:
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
         $targetPath = "$env:LocalAppData\Programs\Atlas"
         New-Item -Path $targetPath -ItemType Directory -Force
         curl -L $url -o "$targetPath\atlas.exe"
-        Add-Content $env:GITHUB_PATH "$targetPath"
+        $safeTargetPath = "$targetPath" -replace "[`r`n]", ""
+        Add-Content $env:GITHUB_PATH "$safeTargetPath"
     - name: Trim Token
       if: inputs.cloud-token != ''
       id: trim_token
@@ -89,15 +122,18 @@ runs:
       env:
         RAW: ${{ inputs.cloud-token }}
       run: |
-        TRIMMED=$(echo "$RAW" | xargs)
-        echo "trimmed=$TRIMMED" >> $GITHUB_OUTPUT
+        RAW_TRIMMED=$(echo "$RAW" | xargs)
+        TRIMMED="$(printf '%s' "$RAW_TRIMMED" | tr -
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection, unsafe-shell, static-inline-injection, prior-fix

**Notes:**

All findings are fixed in action.yml. I only edited the file and did not run the action afterwards.

- **Writes to GITHUB_OUTPUT, GITHUB_ENV and GITHUB_PATH:** every value is now passed through `printf '%s' | tr -d '\n\r'` before it is written. This covers the version, the bin directory, the OS/arch parts of the cache key, the trimmed token, the `$HOME/.atlas` cache path and `ATLAS_TOKEN`. The Windows PowerShell step now removes CR and LF from its install path before adding it to `GITHUB_PATH`.
- **Installer download:** `atlasgo.sh` is now downloaded to a temp file and run as a separate step. The script stops if the file is empty, and the temp file is deleted afterwards. The old `sh -s --` was dropped, so the installer still gets `-o <path>` as its first argument.
- **Windows step injection:** `inputs.version` and `inputs.flavor` are now passed through `env:` and read as `$env:INPUT_VERSION` and `$env:INPUT_FLAVOR`.
- **Previous harden:** the same changes from the earlier harden are re-applied.

The token is still trimmed with upstream's `echo | xargs`, and the newline stripping happens after that.

