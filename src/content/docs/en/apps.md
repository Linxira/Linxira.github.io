---
title: "Applications"
section: apps
order: 0
---

<a href="/en/docs/" style="color:#20B8B0; text-decoration:none; display:inline-block; margin-bottom:1.5rem;">← Back to Docs</a>
<h1>Official Linxira Apps</h1>
<p>Linxira OS ships with a first-party toolchain built around a <strong>reviewed catalog metadata + deterministic transaction backend + read-only/planning security model</strong>: GUI tools only present and plan; real system mutations are executed by a controlled backend. All packages are hosted on the official signed repository <a href="https://github.com/Linxira/linxira-packages/tree/main/x86_64" target="_blank">[linxira]</a> and installed via <code>pacman</code>.</p>

<h2>Daily tools</h2>
<div class="app-grid">
<div class="app-card">
<h3>Linxira Welcome</h3>
<div class="pkg">linxira-welcome</div>
<p>Plasma-native status &amp; routing hub: Home / Status / Help pages, auto-opens on boot. Read-only catalog &amp; receipt display, fixed launcher set.</p>
<span class="tag">GUI</span><span class="tag">autostart</span>
</div>
<div class="app-card">
<h3>Config Hub</h3>
<div class="pkg">linxira-config-hub</div>
<p>Administrator CLI: SSH service &amp; key management, mirrors (Arch/npm/PyPI/AUR/Go/Flatpak), network diagnostics, security posture, read-only catalog queries.</p>
<span class="tag">CLI</span>
<code class="cli">linxira-config ssh status</code>
</div>
<div class="app-card">
<h3>Shelly</h3>
<div class="pkg">shelly</div>
<p>General graphical package manager after install (CLI + GTK UI + update notifications), a friendlier front-end to pacman.</p>
<span class="tag">GUI</span><span class="tag">CLI</span>
</div>
<div class="app-card">
<h3>Linxira Update</h3>
<div class="pkg">linxira-update</div>
<p>System update notifier &amp; maintenance assistant: interactive prompts, systray applet, pre/post update tasks. Driven by a systemd user service. See <a href="/en/docs/updates/">Updates &amp; Rollback</a> for usage.</p>
<span class="tag">tray</span><span class="tag">auto-check</span>
</div>
</div>

<h2>Software installation &amp; runtimes</h2>
<div class="app-grid">
<div class="app-card">
<h3>Package Center</h3>
<div class="pkg">linxira-package-center</div>
<p>Curated app installer (Quick System Software Setup): catalog v3 application tree with a plan/confirm/apply transaction. General software center is Shelly.</p>
<span class="tag">GUI</span>
</div>
<div class="app-card">
<h3>Component Manager</h3>
<div class="pkg">linxira-component-manager</div>
<p>Capability packs / runtimes / toolchains (Quick System Runtime Setup): three-state component tree (required/recommended/optional). Install-only, no uninstall.</p>
<span class="tag">GUI</span>
</div>
<div class="app-card">
<h3>Components</h3>
<div class="pkg">linxira-components</div>
<p>Catalog-bound pacman transaction planner &amp; receipt backend: deterministic plans, SHA-256 canonical JSON digests, root-only pacman, persistent receipts. D-Bus service <code>org.linxira.Components1</code>.</p>
<span class="tag">backend</span><span class="tag">systemd</span>
</div>
<div class="app-card">
<h3>Catalog</h3>
<div class="pkg">linxira-catalog</div>
<p>Reviewed software/component metadata catalog: six-face model (desktops/applications/components/bundles/operations/categories), stable IDs, bundles form a DAG.</p>
<span class="tag">data</span><span class="tag">schema</span>
</div>
</div>

<h2 id="android-runtime">Android runtime (Waydroid)</h2>
<p>The Android runtime is provided by Waydroid. The catalog defines component <code>component-android-runtime</code> (Arch official packages <code>waydroid</code>, <code>android-tools</code>, <code>scrcpy</code>) and workflow bundle <code>bundle-android-runtime</code>. Gaming Manager's Android page reports Wayland, <code>binder</code>/<code>rust_binder</code>, KVM and nested virtualization, GPU vendors, the PulseAudio/PipeWire socket, and Waydroid/<code>adb</code>/<code>scrcpy</code> availability; installation goes through <code>bundle-android-runtime</code> and the catalog-bound plan/confirm transaction of <code>linxira-components</code>.</p>
<p>Image initialization requires explicit user confirmation and runs only the fixed commands <code>waydroid init -s VANILLA</code> and <code>systemctl enable --now waydroid-container.service</code>. Gaming Manager can then start the session and open the Android UI.</p>

<h3><code>linxira-android</code> fixed-operation CLI</h3>
<p><code>linxira-android</code> is registered by <code>linxira-gaming-manager</code> and ships with <code>linxira-gaming-manager</code> 0.4.0. It is a fixed-operation JSON CLI for Zeta and similar automation: it auto-connects to the Waydroid session via ADB and exposes only the fixed commands below.</p>
<table>
<tr><th>Command</th><th>Purpose</th></tr>
<tr><td><code>capabilities</code></td><td>Report host Android environment capabilities</td></tr>
<tr><td><code>status</code></td><td>Report host, Waydroid, and Android status</td></tr>
<tr><td><code>apps [--all]</code></td><td>List installed Android packages (<code>--all</code> includes system packages)</td></tr>
<tr><td><code>ui</code></td><td>Dump the visible accessibility/UI hierarchy as JSON</td></tr>
<tr><td><code>current</code></td><td>Show the foreground Android activity</td></tr>
<tr><td><code>notifications</code></td><td>Read current Android notifications as JSON</td></tr>
<tr><td><code>accessibility</code></td><td>Show Android accessibility settings</td></tr>
<tr><td><code>enable-accessibility &lt;pkg/.Service&gt;</code></td><td>Enable a validated accessibility service component</td></tr>
<tr><td><code>root</code></td><td>Report Android shell root and <code>su</code> status</td></tr>
<tr><td><code>launch &lt;package&gt;</code></td><td>Launch an installed Android package</td></tr>
<tr><td><code>tap &lt;x&gt; &lt;y&gt;</code></td><td>Tap normalised screen coordinates</td></tr>
<tr><td><code>swipe &lt;x1&gt; &lt;y1&gt; &lt;x2&gt; &lt;y2&gt; [--duration ms]</code></td><td>Swipe between two screen coordinates with optional duration</td></tr>
<tr><td><code>key &lt;HOME|BACK|ENTER|...&gt;</code></td><td>Send an allow-listed Android key event</td></tr>
<tr><td><code>type "&lt;text&gt;"</code></td><td>Insert text into the focused Android field</td></tr>
<tr><td><code>screenshot &lt;path&gt;</code></td><td>Save an Android PNG screenshot</td></tr>
</table>
<p>Output contract: each call prints exactly one line of JSON; success is <code>{"ok": true, "data": ...}</code>, failure is <code>{"ok": false, "error": "..."}</code> with a non-zero exit code.</p>
<p><strong>Safety boundary</strong>: no arbitrary Android shell and no arbitrary host root shell; <code>root</code> only reports status (shell UID, <code>su</code> presence, debuggable, build tags, ADB root capability) and never elevates; app-level Magisk/Kitsune root provisioning is not implemented yet; <code>enable-accessibility</code> only accepts and merges a validated <code>&lt;package&gt;/.Service</code> component.</p>

<h2>Hardware &amp; system management</h2>
<div class="app-grid">
<div class="app-card">
<h3>Hardware Driver Manager</h3>
<div class="pkg">linxira-hardware-driver-manager</div>
<p>Hardware/driver reporting &amp; fixed-policy planning UI: consumes chwd-detector output, NVIDIA open/proprietary policy, root read-only diagnostics. Driver Apply limited to Hyper-V/QEMU/VMware.</p>
<span class="tag">GUI</span>
</div>
<div class="app-card">
<h3>Kernel Manager</h3>
<div class="pkg">linxira-kernel-manager</div>
<p>Read-only kernel/boot/initramfs reporting &amp; fixed-policy planning: linux/linux-lts matrix only, GRUB reporting; Apply always backend-not-ready.</p>
<span class="tag">GUI</span><span class="tag">CLI</span>
</div>
<div class="app-card">
<h3>HWD Detector (lhwd)</h3>
<div class="pkg">linxira-hwd-detector</div>
<p>Hardware detection and driver configuration tool (Rust, full CHWD port): no-argument mode emits a read-only JSON report; <code>lhwd</code> provides the full list / autoconfigure / install / remove CLI. See <a href="/en/docs/drivers/">Driver setup</a>.</p>
<code class="cli">lhwd --list · lhwd -a</code>
</div>
<div class="app-card">
<h3>Gaming Manager</h3>
<div class="pkg">linxira-gaming-manager</div>
<p>User-level game library &amp; compatibility workspace: Steam library discovery, import non-Steam .exe (with per-game launch arguments and fixed GameMode / MangoHud / Gamescope wrapper toggles), pinned UMU/Wine runners, restic backups (<code>bundle-gaming-setup</code> now includes <code>restic</code>), Android runtime (Waydroid) management, catalog-bound. See <a href="#android-runtime">Android runtime (Waydroid)</a>.</p>
<span class="tag">GUI</span><span class="tag">Android</span>
</div>
</div>

<h2>Recovery &amp; diagnostics</h2>
<div class="app-grid">
<div class="app-card">
<h3>Recovery Diagnostics</h3>
<div class="pkg">linxira-recovery-diagnostics</div>
<p>Read-only recovery diagnostics &amp; repair planning: pacman-lock diagnosis, live-chroot readiness checks. Snapshot/rollback/repair ops currently apply-backend-not-ready.</p>
<span class="tag">GUI</span>
</div>
<div class="app-card">
<h3>Completion Agent</h3>
<div class="pkg">linxira-completion-agent</div>
<p>First-boot completion flow: binds installer receipt, shows deferred install items. Rejects bad hand-offs; AUR/Flatpak always deferred; reviewed items only.</p>
<span class="tag">GUI</span><span class="tag">autostart</span>
</div>
</div>

<h2>System components</h2>
<div class="app-grid">
<div class="app-card">
<h3>Artwork</h3>
<div class="pkg">linxira-artwork</div>
<p>Official art assets: logo, wallpapers, icons, Plymouth boot animation, welcome banners. Brand color spec &amp; SVG sources.</p>
<span class="tag">assets</span>
</div>
<div class="app-card">
<h3>Hooks</h3>
<div class="pkg">linxira-hooks</div>
<p>System-recognized pacman hooks: os-release / lsb-release / reboot-required / plymouth-initramfs with helper scripts.</p>
<span class="tag">pacman</span>
</div>
<div class="app-card">
<h3>Keyring</h3>
<div class="pkg">linxira-keyring</div>
<p>Linxira package signing public keyring: <code>/usr/share/keyrings/linxira.gpg</code>; auto-added and locally trusted via pacman-key on install.</p>
<span class="tag">signing</span>
</div>
</div>

<h2>Product inclusion policy</h2>
<p>What an image carries follows the <strong>installation scope</strong>, not whether a user selects a software category. Zeta and Bio SDK are independent products: Zeta follows the desktop edition only, and Bio SDK is never part of a default image.</p>
<table>
<tr><th>Product</th><th>Desktop edition (Plasma / COSMIC)</th><th>Headless (full / minimal)</th><th>WSL</th><th>Distribution</th></tr>
<tr><td>Zeta</td><td><strong>Bundled</strong> as the <code>linxira-zeta</code> suite: meta package + <code>linxira-zeta-c-bin</code> + <code>linxira-zeta-ide</code></td><td>Not bundled</td><td>Not bundled</td><td>Built into the desktop image; elsewhere install npm <code>@linxiraos/zeta</code></td></tr>
<tr><td>Bio SDK</td><td>Not bundled</td><td>Not bundled</td><td>Not bundled</td><td>Install from Bioconda / PyPI / GitHub Releases</td></tr>
</table>
<p>The <code>linxira-zeta-c-bin</code> payload alone is on the order of 300 MiB installed (~194 MiB compressed), and the IDE adds about 19 MiB compressed. Shipping the suite in server, minimal or WSL images would inflate every release for no benefit. The desktop image therefore carries the complete bundle, while non-desktop scopes explicitly exclude it. Zeta Terminal remains opt-in and is not part of the default bundle.</p>
<p style="font-size:0.9rem;color:var(--t-text-muted);">This describes the build policy. If an already-published image predates it, the <a href="/en/download/">download page</a> and release notes remain authoritative; the next desktop image is built with this policy.</p>

<h2>Design principles</h2>
<ul style="color:#94a3b8; margin:0.5rem 0 1rem 1.5rem;">
<li><strong>Read-only first</strong>: detectors and diagnostics are read-only; mutations go through a controlled backend.</li>
<li><strong>Catalog-bound</strong>: GUIs only read stable IDs from the catalog — never accept arbitrary arguments/commands/paths.</li>
<li><strong>Planned transactions</strong>: plan → confirm → apply, with persistent receipts.</li>
<li><strong>Signed repository</strong>: every official package is GPG-signed and verified on install.</li>
</ul>
