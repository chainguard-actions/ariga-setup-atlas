<!-- markdownlint-disable -->

# Hardening Report: ariga--setup-atlas/v0.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ariga--setup-atlas/v0.5** was hardened automatically. 10 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Prepare Atlas Install' writes `echo "version=$version" >> "$GITHUB_OUTPUT"`, where $version comes from inputs.version/inputs.flavor through INPUT_VERSION. The value is not passed through printf '%s' | tr -d '\n\r' first, so a newline in the input could inject extra outputs. The same step also writes the inherited $HOME into the dir output without sanitizing it.

Locations:

- `action.yml:33`
- `action.yml:34`

### github-env-injection (severity: high)

Step 'Install Atlas' writes `echo "$ATLAS_BIN_DIR" >> "$GITHUB_PATH"`. ATLAS_BIN_DIR comes from steps.atlas-install.outputs.dir, which is built from the inherited $HOME, and nothing strips newlines before the write.

Locations:

- `action.yml:60`

### github-env-injection (severity: high)

Step 'Trim Token' writes `echo "trimmed=$TRIMMED" >> $GITHUB_OUTPUT`, where TRIMMED comes from inputs.cloud-token through `echo "$RAW" | xargs`. The required printf '%s' | tr -d '\n\r' step is missing, and the $GITHUB_OUTPUT path is unquoted.

Locations:

- `action.yml:93`

### github-env-injection (severity: high)

Step 'atlas-cache' writes `echo "path=$HOME/.atlas" >> $GITHUB_OUTPUT`. $HOME is inherited from the process environment, which the calling workflow can set, and it is written without newline sanitization.

Locations:

- `action.yml:97`

### github-env-injection (severity: high)

Step 'Expose Grant' writes `echo "ATLAS_TOKEN=$TOKEN" >> $GITHUB_ENV`. TOKEN comes from steps.trim_token.outputs.trimmed, which is derived from inputs.cloud-token, and it is written without the printf '%s' | tr -d '\n\r' step. A newline in the value could inject arbitrary environment variables into later steps.

Locations:

- `action.yml:117`

### script-injection (severity: high)

Rule (a): the Windows pwsh step puts expressions straight into the script: `$version = "${{ inputs.version }}"` and `if ("${{ inputs.flavor }}" -ne "") {`. A crafted input can break out of the string and run arbitrary PowerShell. Move them into env: variables and read them as $env:INPUT_VERSION / $env:INPUT_FLAVOR.

Locations:

- `action.yml:76`
- `action.yml:77`

### unsafe-shell (severity: high)

Step 'Install Atlas' pipes remote content straight into a shell: `curl -sSf https://atlasgo.sh | CI=true sh -s -- -o "$ATLAS_BIN_DIR/atlas"`. Download the script to a file, check it, then run it as a separate step.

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
index 4845ac4..c9b7e92 100644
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
+        safe_home="$(printf '%s' "$HOME" | tr -d '\n\r')"
+        safe_os="$(printf '%s' "$RUNNER_OS" | tr -d '\n\r')"
+        safe_arch="$(printf '%s' "$RUNNER_ARCH" | tr -d '\n\r')"
+        echo "dir=$safe_home/.atlas-bin" >> "$GITHUB_OUTPUT"
         # Cache keys cannot contain commas, keep them to a safe character set.
-        echo "key=atlas-bin-v1-$RUNNER_OS-$RUNNER_ARCH-${version//[^A-Za-z0-9._-]/_}-" >> "$GITHUB_OUTPUT"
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
+        safe_dir="$(printf '%s' "$ATLAS_BIN_DIR" | tr -d '\n\r')"
+        echo "$safe_dir" >> "$GITHUB_PATH"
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
+        $safePath = $targetPath -replace "[`r`n]", ''
+        Add-Content $env:GITHUB_PATH $safePath
     - name: Trim Token
       if: inputs.cloud-token != ''
       id: trim_token
@@ -90,14 +123,17 @@ runs:
         RAW: ${{ inputs.cloud-token }}
       run: |
         TRIMMED=$(echo "$RAW" | xargs)
-        echo "trimmed=$TRIMMED" >> $GITHUB_OUTPUT
+        TRIMMED="$(printf '%s' "$TRIMMED" | tr -d '\n\r')"
+        echo "trimmed=$TRIMMED" >> "$GITHUB_OUTPUT"
     - id: atlas
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection, unsafe-shell, static-inline-injection, prior-fix

**Notes:**

I fixed every finding in action.yml, re-applying the changes from the previous harden. Nothing was run or tested.

- **Values written to step outputs, GITHUB_PATH and GITHUB_ENV:** newlines are stripped with printf '%s' | tr -d '\n\r' before every write. This covers the version, HOME, RUNNER_OS/RUNNER_ARCH, ATLAS_BIN_DIR, the trimmed token, the atlas-cache path and ATLAS_TOKEN. Every $GITHUB_OUTPUT and $GITHUB_ENV path is now quoted.
- **Installer download:** the atlasgo.sh installer is no longer piped into sh. The script is saved to a temporary file, the step fails if that file is empty, and then it runs as `CI=true sh "$INSTALL_SCRIPT" -o "$ATLAS_BIN_DIR/atlas"`. I dropped `-s --`, which only made sense when the shell read the script from the pipe. "Check it" here means only that the file isn't empty: there is no checksum or signature check.
- **Windows step:** inputs.version and inputs.flavor now come in through env: and are read as $env:INPUT_VERSION and $env:INPUT_FLAVOR. Line breaks are removed from the target path before it is written to GITHUB_PATH.

