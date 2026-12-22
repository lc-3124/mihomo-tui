mihomo-tui
Manage mihomo proxy networking from the terminal
<lc3124@aliyun.com>

[Introduction]
English README.txt
Chinese README_zhCN.txt

[Platform]
GPLv3.0 | Linux | C++23 | Status: WIP

----------------------------------------------------------------------
Overview:

A terminal interface for managing the mihomo core, written in C++ on top
of the VAWK library.
mihomo: https://github.com/MetaCubeX/mihomo
VAWK:   https://github.com/lc-3124/VAWK
Note: This software does not include mihomo, and its implementation is
unrelated to mihomo.

The software provides a well-designed interactive interface.

Implements a --use subcommand for safely replacing the core configuration,
which can be updated from subscription URLs.

For special network environments (such as campus networks), where UDP/53
drops DNS resolution requests for node domains, REALITY handshakes only
accept Safari's TLS fingerprint, and the subscription's built-in DoH is
often unreachable—causing DNS resolution failures, node domain resolution
failures, REALITY handshake failures, and nodes appearing present but
unusable—this software introduces a compat compatibility fix: it resolves
node domains via multi-round TCP/53 queries, probes by port and pins usable
IPs, uniformly changes nodes' client-fingerprint to safari, and replaces
DNS lists that contain only DoH/domains and no IPs with ordinary DNS servers
available on the local machine. This resolves node domain resolution
timeouts, REALITY handshake failures, and the issue of domestic websites
failing to open due to unavailable subscription DNS, making the
subscription configuration directly usable on the current network.

Built-in are the vaterm (color/input/UTF-8/terminal) and vatui (framebuffer)
layers extracted from VAWK, plus a newly written vawk/widget control layer;
the application layer does not depend on any UI framework.

----------------------------------------------------------------------
Appearance:

- screenshot/looking_1.png
- screenshot/cmd_1.png

----------------------------------------------------------------------
Build:

Dependencies: C++23 compiler, libcurl development headers,
nlohmann/json headers.

  cd ~/work/project/mihomo-tui
  make            # produces build/mihomo-tui
  make test       # component unit tests + --use unit tests + snapshot golden regression
  make check      # syntax-only check on every public header
  make demo       # run the UI with fake data, without connecting to the core

----------------------------------------------------------------------
Run:

  ./build/mihomo-tui                                     # connect to local 127.0.0.1:9090
  ./build/mihomo-tui --api http://127.0.0.1:9090 --fps   # specify port, show fps

----------------------------------------------------------------------
[Keybindings]

Key                       Action
------------------------  ----------------------------------------------------
Tab / Shift-Tab           Switch between logs and nodes
h / l                     Switch to left pane (logs) / right pane (nodes)
j / k                     Move down / up (log line selection, node selection)
↑ / ↓                     Move selected line in logs (detail pane shows full
                          content); move in node list
Enter                     Apply the selected node (PUT to current group)
t                         Global speed test: concurrently test all leaf nodes
                          (--test-jobs adjustable); after completion, if the
                          current node was auto-switched away, it will switch
                          back to the selection before the test
T                         Test latency of only the current row's node
v                         Toggle logs between "compact / raw"
Space                     Pause / resume log following
[ / ]                     Switch proxy group
d / r / g                 Direct / Rule / Global
/                         Filter the current panel (logs or nodes), Enter to
                          apply, Esc to cancel
PgUp PgDn Home End        Log paging / jump to oldest / newest
Mouse                     Click to focus and select, click again to apply
                          node; click segments to switch mode; scroll wheel
                          to scroll
?                         Keybinding help overlay
q / Ctrl-C                Quit

If the mihomo core is not running, the software starts normally and
displays `内核未运行` (Core not running).

The global node speed test does not call the group's own speed test API
(which would make the core rerun the whole group and reselect the fastest),
so it generally does not trigger automatic switching; if external factors
switch it away during the test, the Selector will be switched back to the
node before the test at the end. If you manually switch nodes during the
test, your manual operation takes precedence and no switch-back occurs.

[Logs]

Logs are processed before entering the ring buffer, for example:

  17:20:01 TCP www.google.com → 新加坡01[直连]
  17:20:02 WRN TCP dial 日本01: connection timeout
  17:20:03 ERR rule-set load failed: geosite-cn: no such file

Easy for humans to read.

----------------------------------------------------------------------
Replace core configuration:

  mihomo-tui --use /path/config.yaml
  mihomo-tui --use 'https://.../config?token=...'
  mihomo-tui --use URL                                  # default: automatically apply compat fix
  mihomo-tui --use URL --no-compat                      # write as-is, no compatibility fix
  mihomo-tui --use URL --no-restart                     # write only
  mihomo-tui --use URL --proxy http://127.0.0.1:7890    # download via proxy
  mihomo-tui --use URL --insecure                       # skip certificate verification, self-signed subscription

----------------------------------------------------------------------
Command reference:

--dns <ip[,ip]> overrides the resolution server; the MIHOMO_TUI_DNS
environment variable has the same effect.

  If the subscription's dns.nameserver is a set of DoH servers unreachable
  on the current network, it will cause domestic site dns resolve failed
  (browser symptom: PR_END_OF_FILE_ERROR / connection reset).
  The automatic fix above handles this; --no-compat keeps it as-is.

--compat: force-enable the fix (even if this configuration appears not to
need it).
--no-compat: disable automatic fix, write the whole package as-is.
--snapshot: offscreen rendering

----------------------------------------------------------------------
Known limitations

- Linux only (journalctl / termios / systemctl --user).
- No subscription auto-update, multiple cores, or traffic graphs.
- --use online validation depends on the core running; use --offline
  when the core is not up (at your own risk).
- Component layer deliberately omits: floating windows/z-order, text
  input boxes, tables, theme system — add when needed.

----------------------------------------------------------------------
License

GPL-3.0. include/vaterm/, include/vatui.hpp and src/vaterm/,
src/vatui.cpp are from the VAWK project and are also licensed under
GPL-3.0.
