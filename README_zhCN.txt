mihomo-tui
在终端管理 mihomo 进行代理上网管理
<lc3124@aliyun.com>

[简介]
English   README.txt
中文      README_zhCN.txt

[平台]
GPLv3.0 | Linux | C++23 | Status: WIP

--------------------------------------------------------------------------------
概述：

使用 C++ 在 VAWK 库上编写用于管理 mihomo 内核的终端界面。
mihomo 见：https://github.com/MetaCubeX/mihomo
VAWK   见：https://github.com/lc-3124/VAWK
note: 本软件并不包含 mihomo，实现与 mihomo 无关

软件设计了良好的交互界面

实现 --use 子命令，用来安全地替换内核配置，可从订阅链接更新。

对于特殊的网络环境（比如校园网），由于 UDP/53 会丢弃节点域名的解析请求、
REALITY 握手只接受 safari 的 TLS 指纹、订阅自带的 DoH 常常不可达，导致
DNS 解析失败、节点域名无法解析、REALITY 无法握手，节点看起来都在却无法
正常使用。
本软件引入 compat 兼容修正功能：用 TCP/53 多轮解析节点域名，
并按端口探测后钉成可用 IP，把节点的 client-fingerprint 统一改为 safari，
并把只剩 DoH/域名、没有 IP 的 DNS 列表替换为本机可用的普通 DNS；从而
解决了节点域名解析超时、REALITY 握手失败、订阅 DNS 不可用导致国内网站
打不开的问题，让订阅配置在当前网络下直接可用。

内置了从 VAWK 抽出的 vaterm（颜色/输入/UTF-8/终端）和 vatui（帧缓冲）
两层，加上新写的 vawk/widget 控件层；应用层不依赖任何 UI 框架。

--------------------------------------------------------------------------------
外观：

- screenshot/looking_1.png
- screenshot/cmd_1.png

--------------------------------------------------------------------------------
构建：

[依赖]
C++23 编译器、libcurl 开发头、nlohmann/json 头文件。

[构建]
  cd mihomo-tui
  make            # 生成 build/mihomo-tui
  make test       # 组件单测 + --use 单测 + snapshot golden 回归
  make check      # 检测公共头语法
  make demo       # 假数据跑界面

--------------------------------------------------------------------------------
运行：

  ./build/mihomo-tui                                     # 连本机 127.0.0.1:9090
  ./build/mihomo-tui --api http://127.0.0.1:9090 --fps   # 指定端口，显示 fps

--------------------------------------------------------------------------------
使用：

[快捷键]
按键                      作用
------------------------  ----------------------------------------------------
Tab / Shift-Tab           在日志与节点之间切换
h / l                     切到左窗（日志）/ 右窗（节点）
j / k                     下移 / 上移（日志选行、节点选择）
↑ / ↓                     日志里移动选中行（详情窗显示完整内容）；节点列表里移动
Enter                     应用选中的节点（PUT 到当前分组）
t                         全局测速：并发测所有叶子节点（--test-jobs 可调）；
                          结束后若发现当前节点被自动切走，会切回测速前的选择
T                         只测当前行节点延迟
v                         日志在「精简 / 原始」之间切换
Space                     暂停 / 恢复日志跟随
[ / ]                     切换代理分组
d / r / g                 直连 / 规则 / 全局
/                         过滤当前面板（日志或节点），Enter 应用，Esc 取消
PgUp PgDn Home End        日志翻页 / 跳到最旧 / 最新
鼠标                      点击聚焦并选中，再点一次应用节点；点击分段切模式；滚轮滚动
?                         快捷键帮助浮层
q / Ctrl-C                退出

如果 mihomo 内核没有启动，软件会正常启动，显示 `内核未运行`。

全局节点测速不会调用分组自己的测速接口（那会让内核重跑整组并改选最快），
所以一般不会触发自动切换；万一被测速期间的外部因素切走了，结束时会把
Selector 切回测速前的节点。如果测速过程中你自己手动切了节点，则以你的
手动操作为准，不会回切。

[日志]

日志在进环形缓冲之前会被加工，见样例：

  17:20:01 TCP www.google.com → 新加坡01[直连]
  17:20:02 WRN TCP dial 日本01: connection timeout
  17:20:03 ERR rule-set load failed: geosite-cn: no such file

易于人类观察

--------------------------------------------------------------------------------
替换内核配置：

  mihomo-tui --use /path/config.yaml
  mihomo-tui --use 'https://.../config?token=...'
  mihomo-tui --use URL                                  # 默认自动做兼容修正
  mihomo-tui --use URL --no-compat                      # 原样落盘，不兼容修复
  mihomo-tui --use URL --no-restart                     # 只落盘
  mihomo-tui --use URL --proxy http://127.0.0.1:7890    # 下载走代理
  mihomo-tui --use URL --insecure                       # 跳过证书校验，自签名订阅

--------------------------------------------------------------------------------
指令参考：

--dns <ip[,ip]> 可覆盖解析服务器；MIHOMO_TUI_DNS 环境变量同效。

  订阅自带的 dns.nameserver 若是一组在当前网络不可达的 DoH，会导致国内站
  dns resolve failed（浏览器表现是 PR_END_OF_FILE_ERROR / connection reset）。
  上面的自动修正会处理这种情况；用 --no-compat 则会原样保留。

--compat：强制开启修正（即使这份配置看起来不需要）。
--no-compat：关闭自动修正，整包原样落盘。
--snapshot：离屏渲染

--------------------------------------------------------------------------------
已知限制：

- 只支持
- 不做订阅自动更新、多内核、流量图表。
- --use 的在线校验依赖内核在跑；内核没起来时用 --offline（风险自负）。
- 组件层没做，等VAWK跟进

--------------------------------------------------------------------------------
License

GPL-3.0。include/vaterm/、include/vatui.hpp 与 src/vaterm/、src/vatui.cpp
来自 VAWK 项目，同样以 GPL-3.0 授权。
