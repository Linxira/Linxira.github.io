---
title: "应用清单"
section: apps
order: 0
---

<a href="/zh/docs/" style="color:#20B8B0; text-decoration:none; display:inline-block; margin-bottom:1.5rem;">← 返回文档</a>
<h1>Linxira 官方软件</h1>
<p>Linxira OS 自带一套自研工具链，围绕「<strong>经过审核的 catalog 元数据 + 确定性事务后端 + 只读/规划式安全模型</strong>」构建：GUI 只负责展示与规划，真正的系统修改由受控后端执行。所有软件包托管在 Linxira 官方签名仓库 <a href="https://github.com/Linxira/linxira-packages/tree/main/x86_64" target="_blank">[linxira]</a>，通过 <code>pacman</code> 安装。</p>

<h2>日常工具</h2>
<div class="app-grid">
<div class="app-card">
<h3>Linxira Welcome</h3>
<div class="pkg">linxira-welcome</div>
<p>Plasma 原生状态与路由中心：Home / Status / Help 三页，开机自动打开。只读展示 catalog 与安装 receipt，固定工具启动器。</p>
<span class="tag">GUI</span><span class="tag">自动启动</span>
</div>
<div class="app-card">
<h3>Config Hub</h3>
<div class="pkg">linxira-config-hub</div>
<p>管理员命令行：SSH 服务与密钥管理、镜像源（Arch/npm/PyPI/AUR/Go/Flatpak）、网络诊断、安全状态、catalog 只读查询。</p>
<span class="tag">CLI</span>
<code class="cli">linxira-config ssh status</code>
</div>
<div class="app-card">
<h3>Shelly</h3>
<div class="pkg">shelly</div>
<p>安装后的通用图形化软件包管理器（CLI + GTK 界面 + 更新通知），替代手动 pacman 操作。</p>
<span class="tag">GUI</span><span class="tag">CLI</span>
</div>
<div class="app-card">
<h3>Linxira Update</h3>
<div class="pkg">linxira-update</div>
<p>系统更新通知与维护助手：交互式更新提示、系统托盘小程序、更新前后自定义任务。由 systemd 用户服务驱动。用法详见 <a href="/zh/docs/updates/">系统更新与快照回滚</a>。</p>
<span class="tag">托盘</span><span class="tag">自动检查</span>
</div>
</div>

<h2>软件安装与运行时</h2>
<div class="app-grid">
<div class="app-card">
<h3>Package Center</h3>
<div class="pkg">linxira-package-center</div>
<p>精选应用安装工具（Quick System Software Setup）：catalog v3 应用分类树、plan/confirm/apply 三步事务。通用软件中心由 Shelly 负责。</p>
<span class="tag">GUI</span>
</div>
<div class="app-card">
<h3>Component Manager</h3>
<div class="pkg">linxira-component-manager</div>
<p>能力包 / 运行时 / 工具链选择（Quick System Runtime Setup）：组件三态树（required/recommended/optional），仅安装、不支持卸载。</p>
<span class="tag">GUI</span>
</div>
<div class="app-card">
<h3>Components</h3>
<div class="pkg">linxira-components</div>
<p>目录绑定的 pacman 事务规划与 receipt 后端：确定性 plan、SHA-256 规范 JSON 摘要、root-only pacman、持久 receipt。D-Bus 服务 <code>org.linxira.Components1</code>。</p>
<span class="tag">后端</span><span class="tag">systemd</span>
</div>
<div class="app-card">
<h3>Catalog</h3>
<div class="pkg">linxira-catalog</div>
<p>经审核的软件组件元数据目录：desktops / applications / components / bundles / operations / categories 六面模型，稳定 ID，bundles 组成 DAG。</p>
<span class="tag">数据</span><span class="tag">schema</span>
</div>
</div>

<h2 id="android-runtime">Android 运行时（Waydroid）</h2>
<p>Android 运行时通过 Waydroid 提供，目录中定义组件 <code>component-android-runtime</code>（Arch 官方源软件包 <code>waydroid</code>、<code>android-tools</code>、<code>scrcpy</code>）与工作流 bundle <code>bundle-android-runtime</code>。Gaming Manager 的 Android 页面只读报告 Wayland、<code>binder</code>/<code>rust_binder</code>、KVM 与嵌套虚拟化、GPU 厂商、PulseAudio/PipeWire 套接字，以及 Waydroid/<code>adb</code>/<code>scrcpy</code> 是否可用；安装经 <code>bundle-android-runtime</code> 交由 <code>linxira-components</code> 执行目录绑定的计划与确认事务。</p>
<p>镜像初始化必须由用户显式确认，且只执行固定命令：<code>waydroid init -s VANILLA</code> 与 <code>systemctl enable --now waydroid-container.service</code>。完成后可由 Gaming Manager 启动会话并打开 Android 界面。</p>

<h3><code>linxira-android</code> 固定操作 CLI</h3>
<p><code>linxira-android</code> 由 <code>linxira-gaming-manager</code> 注册，并随 <code>linxira-gaming-manager</code> 0.4.0 提供。它是面向 Zeta 等自动化入口的固定操作 JSON CLI：自动通过 ADB 连接 Waydroid 会话，只暴露下列固定命令。</p>
<table>
<tr><th>命令</th><th>用途</th></tr>
<tr><td><code>capabilities</code></td><td>报告宿主机 Android 环境能力</td></tr>
<tr><td><code>status</code></td><td>报告宿主机、Waydroid 与 Android 状态</td></tr>
<tr><td><code>apps [--all]</code></td><td>列出已安装的 Android 包（<code>--all</code> 包含系统包）</td></tr>
<tr><td><code>ui</code></td><td>以 JSON 导出可见的无障碍/UI 层级</td></tr>
<tr><td><code>current</code></td><td>显示前台 Android Activity</td></tr>
<tr><td><code>notifications</code></td><td>以 JSON 读取当前 Android 通知</td></tr>
<tr><td><code>accessibility</code></td><td>显示 Android 无障碍设置</td></tr>
<tr><td><code>enable-accessibility &lt;pkg/.Service&gt;</code></td><td>启用经校验的无障碍服务组件</td></tr>
<tr><td><code>root</code></td><td>报告 Android shell root 与 <code>su</code> 状态</td></tr>
<tr><td><code>launch &lt;package&gt;</code></td><td>启动已安装的 Android 包</td></tr>
<tr><td><code>tap &lt;x&gt; &lt;y&gt;</code></td><td>点击归一化屏幕坐标</td></tr>
<tr><td><code>swipe &lt;x1&gt; &lt;y1&gt; &lt;x2&gt; &lt;y2&gt; [--duration ms]</code></td><td>在两组屏幕坐标之间滑动，可指定时长</td></tr>
<tr><td><code>key &lt;HOME|BACK|ENTER|...&gt;</code></td><td>发送白名单内的 Android 按键事件</td></tr>
<tr><td><code>type "&lt;text&gt;"</code></td><td>向当前焦点的 Android 输入框插入文本</td></tr>
<tr><td><code>screenshot &lt;path&gt;</code></td><td>保存 Android PNG 截图</td></tr>
</table>
<p>输出契约：每次调用只输出一行 JSON；成功为 <code>{"ok": true, "data": ...}</code>，失败为 <code>{"ok": false, "error": "..."}</code> 并以非零状态退出。</p>
<p><strong>安全边界</strong>：不提供任意 Android shell，也不提供任意宿主 root shell；<code>root</code> 仅报告状态（shell UID、<code>su</code> 是否存在、是否 debuggable、build tags、ADB root 能力），不执行提权；应用层 Magisk/Kitsune root 配置尚未实现；<code>enable-accessibility</code> 只接受并合并经校验的 <code>&lt;package&gt;/.Service</code> 组件。</p>

<h2>硬件与系统管理</h2>
<div class="app-grid">
<div class="app-card">
<h3>Hardware Driver Manager</h3>
<div class="pkg">linxira-hardware-driver-manager</div>
<p>硬件/驱动报告与固定策略规划 UI：消费 chwd-detector 输出、NVIDIA open/proprietary 策略、root 只读诊断；驱动 Apply 仅限 Hyper-V/QEMU/VMware。</p>
<span class="tag">GUI</span>
</div>
<div class="app-card">
<h3>Kernel Manager</h3>
<div class="pkg">linxira-kernel-manager</div>
<p>内核/启动/initramfs 只读报告与固定策略规划：仅支持 linux/linux-lts 矩阵、GRUB 报告；Apply 恒为 backend-not-ready。</p>
<span class="tag">GUI</span><span class="tag">CLI</span>
</div>
<div class="app-card">
<h3>HWD Detector（lhwd）</h3>
<div class="pkg">linxira-hwd-detector</div>
<p>硬件检测与驱动配置工具（Rust，完整 CHWD 移植）：无参输出只读 JSON 检测报告；<code>lhwd</code> 命令提供 list / autoconfigure / install / remove 完整 CLI。详见<a href="/zh/docs/drivers/">驱动配置</a>。</p>
<code class="cli">lhwd --list · lhwd -a</code>
</div>
<div class="app-card">
<h3>Gaming Manager</h3>
<div class="pkg">linxira-gaming-manager</div>
<p>用户级游戏库与兼容性工作区：Steam 库发现、导入非 Steam .exe（支持 per-game 启动参数与固定 GameMode / MangoHud / Gamescope 包装开关）、固定 UMU/Wine runner、restic 备份（<code>bundle-gaming-setup</code> 现包含 <code>restic</code>）、Android 运行时（Waydroid）管理、catalog 绑定。详见<a href="#android-runtime">Android 运行时（Waydroid）</a>。</p>
<span class="tag">GUI</span><span class="tag">Android</span>
</div>
</div>

<h2>恢复与诊断</h2>
<div class="app-grid">
<div class="app-card">
<h3>Recovery Diagnostics</h3>
<div class="pkg">linxira-recovery-diagnostics</div>
<p>只读恢复诊断与修复规划：pacman-lock 诊断、live-chroot 就绪检查；快照/回滚/修复操作当前均为 apply-backend-not-ready。</p>
<span class="tag">GUI</span>
</div>
<div class="app-card">
<h3>Completion Agent</h3>
<div class="pkg">linxira-completion-agent</div>
<p>首次联网完成流程：绑定 installer receipt、展示延后安装项。拒绝错误交接，AUR/Flatpak 一律延后，仅展示 reviewed 项。</p>
<span class="tag">GUI</span><span class="tag">自动启动</span>
</div>
</div>

<h2>系统组件</h2>
<div class="app-grid">
<div class="app-card">
<h3>Artwork</h3>
<div class="pkg">linxira-artwork</div>
<p>官方美术资源：Logo、壁纸、图标、Plymouth 启动动画、欢迎横幅。品牌色规范与 SVG 源文件。</p>
<span class="tag">资源</span>
</div>
<div class="app-card">
<h3>Hooks</h3>
<div class="pkg">linxira-hooks</div>
<p>系统识别的 pacman hooks：os-release / lsb-release / reboot-required / plymouth-initramfs 与配套脚本。</p>
<span class="tag">pacman</span>
</div>
<div class="app-card">
<h3>Keyring</h3>
<div class="pkg">linxira-keyring</div>
<p>Linxira 包签名公钥环：<code>/usr/share/keyrings/linxira.gpg</code>，安装时自动 pacman-key 添加并本地信任。</p>
<span class="tag">签名</span>
</div>
</div>

<h2>产品附带策略</h2>
<p>镜像带什么由<strong>安装范围</strong>决定，不由用户是否勾选某个软件分类决定。Zeta 与 Bio SDK 都是独立产品：前者只跟桌面版走，后者不进入任何默认镜像。</p>
<table>
<tr><th>产品</th><th>桌面版（Plasma / COSMIC）</th><th>无桌面（完整 / 最小）</th><th>WSL</th><th>分发方式</th></tr>
<tr><td>Zeta</td><td><strong>预装</strong> <code>linxira-zeta</code> 全家桶：元包 + <code>linxira-zeta-c-bin</code> + <code>linxira-zeta-ide</code></td><td>不预装</td><td>不预装</td><td>桌面镜像内置；其他场景可自行安装 npm <code>@linxiraos/zeta</code></td></tr>
<tr><td>Bio SDK</td><td>不预装</td><td>不预装</td><td>不预装</td><td>Bioconda / PyPI / GitHub Releases，按上游说明安装</td></tr>
</table>
<p>仅 <code>linxira-zeta-c-bin</code> 的安装体积就在 300 MiB 量级（压缩包约 194 MiB），IDE 再增加约 19 MiB 压缩体积；把整套放进服务器、最小安装或 WSL 会让每个 release 无谓膨胀。因此桌面镜像携带完整套件，非桌面范围显式排除。Zeta Terminal 仍按需安装，不默认入包。</p>
<p style="font-size:0.9rem;color:var(--t-text-muted);">本文描述构建策略。当前已发布镜像如果早于该策略，附带状态以<a href="/zh/download/">下载页</a>和发布说明为准；下一次桌面镜像按此策略构建。</p>

<h2>设计原则</h2>
<ul style="color:#94a3b8; margin:0.5rem 0 1rem 1.5rem;">
<li><strong>只读优先</strong>：检测器与诊断只读，修改一律走受控后端。</li>
<li><strong>目录绑定</strong>：GUI 只从 catalog 读取稳定 ID，绝不接受任意参数/命令/路径。</li>
<li><strong>规划式事务</strong>：plan → confirm → apply，receipt 持久记录结果。</li>
<li><strong>签名仓库</strong>：所有官方包经 GPG 签名，安装时校验。</li>
</ul>
