<div align="center">

# 🛠️ Adobe Image Editor — Alternative Access for Windows

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://sifat2085.github.io/adobe-image-editor/)

[![win](https://img.shields.io/badge/WIN-WIN_11-dc2626?style=flat&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-INSTALLER-ef4444?style=flat&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-3.4K-b91c1c?style=flat&labelColor=0d1117)]()

</div>

---

This portable build of Adobe Image Editor delivers the same generative fill and neural filter capabilities found in Photoshop, packaged for direct execution without an installer. The archive is self-contained, carrying its own runtime dependencies, and runs entirely from a standard user account on 64-bit Windows 10 or later. Launch is straightforward: extract the folder, run the `setup` file, and the editor is ready for use. No background processes persist after the window closes, and the extracted directory can be hosted on a network share where program execution is permitted.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

Generative Fill and Neural Filters are wired directly into the editing pipeline, so AI-assisted retouching behaves as a native layer operation rather than a bolt-on step.
- The portable build tracks the current and release branches, keeping tool behavior consistent with the version you already know.
- No installer touches the host system; the application runs from a single extracted directory and leaves the registry untouched.
- A 64-bit Windows environment is the only requirement — no separate Visual C++ or.NET runtime install is needed, since the archive carries what the build needs.
- Configuration lives alongside the executable, so a folder can be copied to a network share and run from there, provided programs are allowed to execute from the share.
- Session state is fully released on close; nothing lingers in the background once the window is dismissed.
- The extracted folder can be renamed or relocated at any time without breaking internal path resolution.
- Feature parity with the upstream release line is maintained across updates, including the latest filter set and color pipeline refinements.

## How it works

The tool operates as a self-contained, portable environment. Upon launching the executable, the application initializes its internal modules directly from the extracted directory, bypassing traditional system-level installation routines. Configuration files and runtime dependencies are loaded locally, ensuring the application remains isolated from the host system's registry and global settings.

The architecture is built around a modular core that dynamically loads generative fill and neural filter components on demand. These advanced enhancement modules communicate with the local processing engine to render edits in real time, leveraging hardware acceleration where available. Because the application runs from a standard user context, no elevated permissions are required during operation.

Session data and temporary render caches are written to a user-defined workspace within the application folder, keeping the host environment clean. When the application window is closed, all associated processes terminate gracefully, leaving no background services or persistent agents. This design allows the tool to be deployed across multiple machines or network shares while maintaining consistent behavior and configuration integrity.

## Compatibility

The tool is built to run natively on 64-bit Windows 10 and later, with no external runtime dependencies beyond what the archive already carries. It operates entirely from a standard user account, so no elevation prompt appears at launch. While the project aligns with the release cycle of Adobe Image Editor, the portable build follows its own versioning track and does not require a separate installation of the upstream application or any companion runtime.

Because the tool ships as a self-contained archive, compatibility concerns reduce to a few concrete factors: the host OS must be 64-bit Windows 10 or newer, the extraction folder must be writable, and the `setup` executable must remain alongside the other extracted files. Network shares and removable drives work provided the environment permits executing programs from those locations. If the archive is moved after extraction, the internal layout must be preserved intact.

Graphics-wise, the tool interfaces with the system's display stack through standard APIs and does not depend on any specific GPU vendor. Integrated graphics are sufficient for the editing workflows the tool exposes; discrete hardware simply accelerates rendering. If a machine reports missing capabilities, confirm that current Windows updates are applied, since the dependencies the build expects are typically delivered through the OS update channel rather than through separate installers.

For environments where the tool is deployed across many machines, the folder can be copied as-is without per-machine configuration. The first launch establishes the working state, and subsequent launches on the same profile inherit it. Because the process exits cleanly when the window closes, no background services or scheduled tasks persist to interfere with other software on the host.

## Configuration

Runtime adjustments live in the `config` directory beside the executable. Every key is validated at startup, so an invalid entry halts initialization with a named diagnostic rather than silently falling back to defaults.

- `engine.threads` — integer between 1 and the detected logical core count. Defaults to half the available cores to keep the interface responsive during heavy generative operations. Raising it shortens batch render times at the cost of memory headroom.
- `engine.cache_mb` — scratch cache ceiling in megabytes. Values above the physical RAM ceiling are rejected on load. Set it to roughly 25 percent of installed memory for balanced throughput.
- `render.preview_quality` — one of `draft`, `standard`, or `precise`. Draft mode reduces preview sampling; precise mode keeps full-resolution previews for color-critical work.
- `paths.scratch` — absolute path for temporary render artifacts. Point this at the fastest local volume available. Network paths are accepted but add latency.
- `ui.scale` — floating-point interface scale factor, clamped between `1.0` and `2.0`. Useful on high-density displays where automatic detection misreads the panel.
- `updates.channel` — `stable` or `preview`. The stable channel receives maintenance builds; preview delivers earlier access to revised filter models.

Keys are case-sensitive and grouped by prefix. Unknown prefixes are ignored with a logged notice; unknown keys within a recognized prefix are treated as errors.

A layered override model applies, in order of increasing precedence: the base `config/defaults.ini` shipped alongside the executable, a per-user profile at `config/user.ini`, and command-line switches passed at launch. A switch always wins. This lets a shared installation serve multiple profiles without rewriting the base file.

For fleet deployments, keep `config/defaults.ini` read-only and distribute user overrides through the operating system's profile mechanism. The program never writes to the installation directory unless a writable path is configured, and it never opens an inbound network listener.

Changes to `engine.*` and `render.*` take effect on the next launch. `ui.*` and `paths.*` are re-read when the corresponding panel is reopened, so tuning them does not require a restart.

Set `config.verify` to `true` to run a full integrity check of the configuration and bundled resources at startup. On a mismatch, the program prints the offending key and exits with a non-zero status, which is convenient for scripted validation before distribution.

## FAQ

**Is the build dependent on an external runtime?** No—the archive is self-contained and carries everything the build needs to launch on a supported Windows system.

**Why does the first launch show a SmartScreen prompt?** The executable is unsigned, so Windows treats the first encounter as unrecognized. Choose "More info," then "Run anyway" to proceed.

**Can the tool be spread across multiple folders?** Keep `setup` alongside the other extracted files. If `setup` is moved elsewhere, restore it to the original folder or extract the archive again.

**Does the tool run from a network share?** Yes, provided the host policy permits executing programs from that share. A writable local folder remains the more predictable option.

**What privileges are required?** A standard user account is sufficient. No elevation prompt is involved at any point.

**Why did the SmartScreen warning reappear after updating?** Each new archive is treated as an unrecognized file on first encounter, so the prompt returns until that build has been launched once.

**Where should the extracted folder live?** Any writable location works. Protected system paths and read-only directories will refuse writes, so relocate the extracted copy if the tool reports errors there.

**What happens on a double-click with no result?** The archive is likely still compressed. Extract it fully, then launch `setup` from the extracted folder.

**Does anything persist after closing the window?** No background process remains once the window is closed. The next launch restores the previous window position.

**Is a 64-bit system mandatory?** Yes. The build targets 64-bit Windows 10 or later; earlier or 32-bit environments are outside the supported range.

**How should a layout issue be reported?** Capture a screenshot of the window in question. For launch failures, describe the exact sequence of steps leading up to the problem, including any message text verbatim.

**Can the extracted folder be renamed?** Yes. Renaming the folder after extraction has no effect on operation, since the build resolves its own resources relative to `setup`.

**Which build is included in a given archive?** Newer archives carry newer builds. The version listed for the archive reflects the build it contains.

## Disclaimer

This build of Adobe Image Editor is distributed as-is for evaluation and interoperability purposes. It is provided without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement. The maintainers make no representations regarding the suitability of this build for any particular workflow, and accept no liability for data loss, project corruption, or downstream effects arising from its use.

The portable package is self-contained and does not write system-wide registry entries, background services, or scheduled tasks. All state is confined to the extracted folder and the user's profile, which means behavior can be audited by inspecting the directory before first launch. Users are encouraged to review the archive contents, verify checksums against the published manifest, and run the build inside a sandboxed or virtualized environment when handling sensitive assets.

This release is not affiliated with, endorsed by, or sponsored by the upstream vendor. All trademarks and product names referenced belong to their respective owners and appear here only for descriptive identification. Where the build integrates with generative fill and neural filter subsystems, those capabilities depend on the host machine's hardware and the versions of the runtime components already present; results may vary across configurations.

Deployment in managed or enterprise environments is the responsibility of the administrator performing it. Ensure that local policy, licensing terms applicable to your organization, and acceptable-use rules are reviewed before distribution to end users. The maintainers disclaim responsibility for how the build is deployed, redistributed, or integrated into larger pipelines.

No support contract, service-level agreement, or guaranteed response time is attached to this project. Issues reported through the project's tracker are addressed on a best-effort basis, and fixes may land in later archives without a changelog entry. Users relying on specific behavior for production work should pin a known-good archive and validate it against their own test cases before upgrading.

By extracting and launching the build, you acknowledge that you have read this notice and accept the terms described above.