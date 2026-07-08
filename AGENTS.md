# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is
This is **Adobe Brackets** (circa 2012), a desktop code editor whose UI/logic is written
in HTML/CSS/JS and normally runs inside a **native CEF/Chromium shell** that lives in a
*separate* repository (`adobe/brackets-app`). This repo is only the web layer. There is
no `package.json`, bundler, or JS build step — modules load at runtime via RequireJS, and
`src/index.html` compiles LESS in-browser at runtime.

### Dependencies = git submodules (with one gotcha)
Third-party libs are git submodules defined in `.gitmodules`. The startup update script
initializes them, but note two non-obvious issues it works around:
- All submodule URLs in `.gitmodules` use `git@github.com:` (SSH). They are overridden to
  HTTPS in local git config so they can be cloned without SSH keys.
- The `src/thirdparty/CodeMirror2` submodule points at `adobe/CodeMirror2`, which **no
  longer exists on GitHub**. The adobe fork tracked upstream, and the pinned commit
  (`9fa9ea78…`) is still reachable in `codemirror/codemirror5`, so that submodule's URL is
  redirected there. Do not "fix" `.gitmodules` back to the adobe URL — it 404s.

### Running / developing on Linux (important limitation)
The full editor and the Jasmine test suite (`test/SpecRunner.html`) both require the
native `brackets.fs` / `brackets.app` APIs injected by the CEF shell. That shell is
Mac/Windows-only for this vintage and is **not available on Linux**, so file editing and
the automated unit tests **cannot run headless here**.

What *does* run on Linux for developing the web layer: serve the repo with a static HTTP
server and open the app in Chrome:
```
python3 -m http.server 8000      # run from the repo root
# then open http://localhost:8000/src/index.html
```
Expected behavior in a plain browser: RequireJS/jQuery/CodeMirror load, LESS compiles at
runtime, the full UI chrome (sidebar, menu bar) renders and menus work, and a modal
"Brackets doesn't run in browsers yet." dialog appears (native fs is absent). This is the
normal, expected result — use it to verify the environment/module graph is healthy.

### Lint / build (no CLI)
- **Lint:** there is no lint CLI. JSLint runs *inside* the app only (`src/language/JSLintUtils.js`).
- **Build:** there is no JS build. Optional CSS precompile via `make build` in `src/styles/`
  (needs `lessc`); not needed in dev because LESS compiles at runtime.
