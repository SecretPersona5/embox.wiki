<html><head></head><body><h1>Switching LVGL Version in Embox</h1>
<p>Embox supports multiple versions of <a href="https://lvgl.io/">LVGL</a>.
This page explains how to select the desired version via <code>conf/mods.conf</code>.</p>
<h2>Available Versions</h2>

Version | Status
-- | --
v7.10.0 | Supported
v7.11.0 | No patch
v8.1.0 | Not working
v9.2.2 | Supported


<h2>How to Switch</h2>
<p>Open <code>conf/mods.conf</code> and set the <code>lvgl_version</code> parameter.</p>
<p>Note: v9.x.x uses different port module names (with <code>_v9</code> suffix).</p>
<p><strong>For v7.x.x / v8.x.x:</strong></p>
<pre><code>include third_party.lib.lvgl(lvgl_version="v7.10.0")
include third_party.lib.lvgl_display_port_memcpy
include third_party.lib.lvgl_input_dev_port
include project.lvgl.cmd.lvgl_demo
</code></pre>
<p><strong>For v9.x.x:</strong></p>
<pre><code>include third_party.lib.lvgl(lvgl_version="v9.2.2")
include third_party.lib.lvgl_display_port_memcpy_v9
include third_party.lib.lvgl_input_dev_port_v9
include project.lvgl.cmd.lvgl_demo
</code></pre>
<h2>Config Files by Version</h2>
<p>Different versions use different configuration files in <code>conf/lvgl/</code>:</p>
<ul>
<li><strong>v7.x.x</strong> uses <code>lvgl/lv_conf.h</code> and <code>lvgl/lv_ex_conf.h</code></li>
<li><strong>v8.x.x and v9.x.x</strong> use <code>lvgl/lv_demo_conf.h</code></li>
</ul>
<p>After switching, rebuild:</p>
<pre><code>make
</code></pre>
<h2>See Also</h2>
<ul>
<li><a href="https://github.com/embox/embox/wiki/LVGL">LVGL</a> — general LVGL usage in Embox</li>
<li><a href="https://github.com/embox/embox/wiki/Mybuild">Mybuild</a> — build system reference</li>
</ul></body></html># Switching LVGL Version in Embox

Embox supports multiple versions of [[LVGL](https://lvgl.io/)](https://lvgl.io/).
This page explains how to select the desired version via `conf/mods.conf`.

## Available Versions

| Version   | Status      |
|-----------|-------------|
| `v7.10.0` | Supported   |
| `v7.11.0` | No patch    |
| `v8.1.0`  | Not working |
| `v9.2.2`  | Supported   |

## How to Switch

Open `conf/mods.conf` and set the `lvgl_version` parameter.

Note: v9.x.x uses different port module names (with `_v9` suffix).

**For v7.x.x / v8.x.x:**

```
include third_party.lib.lvgl(lvgl_version="v7.10.0")
include third_party.lib.lvgl_display_port_memcpy
include third_party.lib.lvgl_input_dev_port
include project.lvgl.cmd.lvgl_demo
```

**For v9.x.x:**

```
include third_party.lib.lvgl(lvgl_version="v9.2.2")
include third_party.lib.lvgl_display_port_memcpy_v9
include third_party.lib.lvgl_input_dev_port_v9
include project.lvgl.cmd.lvgl_demo
```

## Config Files by Version

Different versions use different configuration files in `conf/lvgl/`:

- **v7.x.x** uses `lvgl/lv_conf.h` and `lvgl/lv_ex_conf.h`
- **v8.x.x and v9.x.x** use `lvgl/lv_demo_conf.h`

After switching, rebuild:

```
build your template
(for example)
make confload-project/lvgl/arm_qemu
make
```

## See Also

- [[LVGL](https://github.com/embox/embox/wiki/LVGL)](https://github.com/embox/embox/wiki/LVGL) — general LVGL usage in Embox
- [[Mybuild](https://github.com/embox/embox/wiki/Mybuild)](https://github.com/embox/embox/wiki/Mybuild) — build system reference