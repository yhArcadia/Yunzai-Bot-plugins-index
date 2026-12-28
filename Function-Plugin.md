## 功能类插件索引

<!-- [GUOBA:FUNCTION_PLUGIN:BEGIN] 锅巴插件访问标记，请勿移动 -->

<!-- 请在表首添加新行 -->
| 名称  |  作者  | 备注  |
|-------| ----- |------ |
| [QQ 掉线提醒 (Huitian-offline-alert)](https://github.com/OriginSXC/Huitian-offline-alert) | [@OriginSXC](https://github.com/OriginSXC) | 适用于 TRSS-Yunzai 和 Miao-Yunzai。QQ 号登录失效时提醒主人，支持重复提醒、恢复通知和锅巴面板配置。TRSS-Yunzai 监控 OneBot v11 正向 WebSocket（NapCat、Snowluma、LLOneBot 等），由另一个账号私聊；Miao-Yunzai 监控 icqq，通过 Server酱、IYUU、飞书推送。[Gitee 镜像](https://gitee.com/OriginSXC/Huitian-offline-alert) |
| [HeiMiao](https://gitee.com/Kokomitianqing/HeiMiao) |  [@Kokomitianqing](https://gitee.com/Kokomitianqing) | 给Miao-plugin做的黑夜主题，旧界面看腻了，换个新界面，0手搓纯AI制作。 |
| [QQBot适配器（QQBot-Plugin）](https://gitee.com/wind-trace-typ/Yunzai-QQBot-Plugin) |  [@风之迹](https://gitee.com/wind-trace-typ) | 基于[TRSS版QQBot-Plugin](https://gitee.com/TimeRainStarSky/Yunzai-QQBot-Plugin)做出的改版，跟随平台更新同步跟进，新增包含扫码登录、全量、批量禁言、批量踢人、入群审批、素材、菜单管理等功能，搭配[聚合图床插件(ImageBed-Plugin)](https://gitee.com/wind-trace-typ/ImageBed-Plugin)使md图片无需经本地http服务器发送非常方便 |
| [指令帮助 (command-help-plugin)](https://gitee.com/longhengmu/command-help-plugin) | [@龙横木](https://gitee.com/longhengmu) | 适配云崽与 JiuLi，读取已加载插件的指令，支持中文插件查询、关键词与插件内搜索、优先级和用途说明、只读匹配测试及冲突诊断。[GitHub 镜像](https://github.com/cchanlan/command-help-plugin) |
| [qq-official-bot-plugin](https://gitee.com/XingYunStar/qq-official-bot-plugin) | [@星陨](https://gitee.com/XingYunStar) | [QQBot-Plugin](https://gitee.com/TimeRainStarSky/Yunzai-QQBot-Plugin)使用的SDK[`qq-group-bot`](https://www.npmjs.com/package/qq-group-bot)已停止更新。本插件使用持续更新的SDK[`qq-official-bot`](https://www.npmjs.com/package/qq-official-bot)，可直接使用AppID和AppSecret连接，而旧版额外需token，现已获取不到，相对于旧版新增的功能有：禁言、踢人、撤回、群信息、成员信息、群通知、入群审批、URL处理、引用消息、自动重连、WebUI，[新增功能](https://gitee.com/XingYunStar/qq-official-bot-plugin/tree/main#%E6%96%B0%E7%89%88%E6%94%AF%E6%8C%81%E4%BA%86%E4%BB%80%E4%B9%88) [GitHub 镜像](https://github.com/XingYunStar/qq-official-bot-plugin) |
| [AI-State-Plugin (AI 状态与重置监控)](https://github.com/LiuYunLingNai/AI-State-Plugin) | [@LiuYunLingNai](https://github.com/LiuYunLingNai) | 面向 TRSS-Yunzai / Miao-Yunzai 的 AI 额度重置与官方服务状态聚合监控插件，支持 Codex Reset（公开重置、24/48h 概率预测与本地 /status 个人额度倒计时）、Gemini Reset（Google Antigravity 公开重置与预告）及 DeepSeek 官方核心组件状态与事故恢复追踪，提供 #ai状态 一图总览、三平台独立群订阅定时播报与逐目标重试、Clarity / Obsidian 双主题图片卡片渲染及锅巴面板配置，零额外第三方依赖。 |
| [Yunzai-LLM-Plugin](https://github.com/KCFindstr/Yunzai-LLM-Plugin) | [@KCFindstr](https://github.com/KCFindstr) | 适用于云崽的大模型对话插件，支持主流协议接入与提示词缓存，内置 Web 可视化管理面板、细粒度额度控制、分层记忆、机器人电脑、定时任务等特性。支持通过决策模型智能选择思考强度和主动回复。 |
| [JiuLi-Plugin](https://github.com/RainFoam0693/JiuLi-Plugin) | [@RainFoam0693](https://github.com/RainFoam0693) | 基于原 TRSS 插件继续维护的多功能工具插件，提供二维码生成与识别、QQ 账号档案（ICQQ）、Markdown 渲染、代码高亮、系统信息、远程命令与文件管理，内置图片插件市场和安装器，支持 QQ 官机原生按钮，图片日志为 JiuLi 适配。 |
| [鱼鱼找鸡 (yunzai-plugin-fish-chicken)](https://github.com/1055169799/fish-chicken) | [@Jinx](https://github.com/1055169799) | 引用一张图，发「#这是什么鸡 / #这是哪只鸡」反查 coser 的社媒账号；多引擎（谷歌 Lens、SauceNAO、trace.moe、Yandex、百度识图），全局搜图间隔防 SauceNAO 429、图片缓存、每日配额，支持锅巴面板配置。 |
| [Yunzai Guard (yunzai-guard)](https://github.com/Admilkk/yunzai-guard) | [@Admilkk](https://github.com/Admilkk) | 插件行为审计与权限管控，支持 TRSS-Yunzai 与玖璃。记录每个插件的网络、文件、进程、端口与原生扩展行为，可按插件设置拦截规则，异常行为与拦截推送给主人，带网页控制台、行为画像与一键更新。默认模式用于观察和管控正常插件，隔离不可信插件需开启系统隔离 |
| [伊伊插件 (YIYI-Plugin)](https://gitee.com/IKUN-HUANG/YIYI-Plugin) | [@煌](https://gitee.com/IKUN-HUANG) | [GitHub 镜像](https://github.com/IKUN-HUANG/YIYI-Plugin) · 可能没啥用的插件. |
| [ChatAI (chatai-plugin)](https://github.com/XxxXTeam/chatai-plugin) | [@XxxXTeam](https://github.com/XxxXTeam) | 基于 chatgpt-plugin 重构的 Yunzai AI 聊天插件，支持 OpenAI、Gemini、Claude、DeepSeek 等多模型切换，内置 50+ 工具并兼容 MCP 协议（stdio/npm/SSE/HTTP），提供多轮上下文与用户/群组会话隔离、长期记忆与用户画像、人格预设、知识库与 RAG、AI 绘图与语音合成、伪人模式与主动聊天，附带 Web 管理面板。 |
| [chi-plugin (吃什么)](https://gitcode.com/shiomon/chi-plugin.git) | [@shiomon](https://gitcode.com/shiomon) | TRSS-Yunzai 吃什么随机菜插件，也兼容管机QQBot按钮。370 道菜谱10 个分类370 张成菜图。|
| [名言卡片 (quote-card)](https://github.com/Looking08/yunzai-plugin-quote-card) | [@Looking08](https://github.com/Looking08) | 引用一条消息回复 #名言 即可生成玻璃质感名言卡片，支持自定义背景图槽位、随机配色和长文本自动缩放，复用 Yunzai 自带 puppeteer 渲染，零第三方依赖。 |
| [DingTalk-Plugin (钉钉适配器插件)](https://github.com/lylncode/DingTalk-Plugin) | [@dmmdekkd](https://github.com/dmmdekkd) [@LiuYunLingNai](https://github.com/LiuYunLingNai) | 基于钉钉开放平台 Stream 模式的 TRSS-Yunzai 钉钉适配器插件，支持单聊/群聊消息收发与群管理，支持 Markdown、互动卡片按钮、图片/语音/视频/文件等消息类型，支持多账号与锅巴面板配置。 |
| [DouYin-Plugin (抖音适配器插件)](https://github.com/CialloJS/DouYin-Plugin) | [@3774177076](https://github.com/3774177076) | 基于 [douyin.ts](https://github.com/CialloJS/douyin.ts) SDK 的 TRSS-Yunzai 抖音适配器插件，支持私聊/群聊消息收发与编辑、图片/视频/语音/文件/表情/位置等多种消息类型，以及撤回、已读、表情回应、好友增减、群成员增减等事件处理，支持扫码登录多账号、配置热更新自动重连 |
| [DeepChat (deep-chat-plugin)](https://gitee.com/qiderendeqiao/deep-chat-plugin) | [@qiderendeqiao](https://gitee.com/qiderendeqiao) | 接入 OpenAI / Anthropic 兼容 API 的拟人聊天插件，支持按句号问号分条回复、AI 名称与关键词触发、逐模型图片输入能力、每个群与私聊独立开关、主人与管理员权限、锅巴面板配置与图片帮助，零第三方依赖。[GitHub 镜像](https://github.com/FeatherCloudSky/DeepChat-plugin) |
| [chenai](https://gitee.com/Gob1ing/chenai) | [@Gob1ing](https://gitee.com/Gob1ing) | 一个使用miao-plugin数据输出图鉴的插件 |
| [表情包插件 (meme-plugin)](https://gitee.com/longhengmu/meme-plugin) | [@龙横木](https://gitee.com/longhengmu) | 给云崽装上 900 多个表情包：中文指令出图、网页版做图、表情搜索与列表、抽 CP 与整活、套娃动图、分群排行。[GitHub 镜像](https://github.com/cchanlan/meme-plugin) |
| [中转站签到插件 (relay-checkin-plugin)](https://gitee.com/longhengmu/relay-checkin-plugin) | [@龙横木](https://gitee.com/longhengmu) | 中转站自动签到与余额查询，站点类型自动识别，支持手动与定时签到，结果出图、数据按用户隔离。本仓库为 Fork（上游 [Cat-bl/relay-checkin-plugin](https://github.com/Cat-bl/relay-checkin-plugin)）。[GitHub 镜像](https://github.com/cchanlan/relay-checkin-plugin) |
| [锅巴插件 Next (guoba-plugin-next)](https://gitee.com/longhengmu/guoba-plugin-next) | [@龙横木](https://gitee.com/longhengmu) | 云崽网页端后台管理与插件市场，Fork 自 guoba-plugin 并重写整套前端，已适配 Miao-Yunzai、TRSS-Yunzai 及其 fork。[GitHub 镜像](https://github.com/cchanlan/guoba-plugin-next) |
| [抖音续火（douyin-auto-spark）](https://github.com/LiuYunLingNai/douyin-auto-spark) | [@LiuYunLingNai](https://github.com/LiuYunLingNai) | 一个利用playwright打开抖音进行续火的插件，支持自定义续火内容和多用户使用 |
| [X-plugin](https://github.com/Muoan/X-plugin) | [@墨安](https://github.com/Muoan) | X【推特】解析/下载/查询/搜索/插件~虾片我管不住奥，支持web面板 |
| [Gscore-Adapter](https://github.com/xiowo/yunzai-gscore-adapter) | [ @MortalCat ](https://gitee.com/xiowo) | 一个适用于Yunzai的早柚适配器. |
| [gi-nanoka-plugin](https://gitee.com/wisped/gi-nanoka-plugin) | [@wisped](https://gitee.com/wisped) | 一只给gi.nanoka.cc拍照的夏洛蒂。 |
| [Secluded-Adapter](https://github.com/Lovely02Y/Secluded-Adapter) | [@Lovely02Y](https://github.com/Lovely02Y) [@Senior Horikawa](https://github.com/SeniorHorikawa) | 一个普通的协议适配器 |
| [kh-plugin](https://github.com/yhArcadia/kh-plugin) | [@渔火Arcadia](https://github.com/yhArcadia) | 群成员**头像**、**昵称**记录留档工具，有效制裁群友“改头换面”、秽土转生。(如链接打不开请把github换成gitee) |
| [AQing-plugin](https://github.com/mldqzs/AQing-plugin) | [@明るい青紫色](https://github.com/mldqzs) | 基于 TRSS-Yunzai 的综合娱乐小插件，集群管、复读禁言、状态图、扫雷、五子棋、音乐/视频/图文解析、每日日报、涩图打分、图片混淆、禁漫天堂、塔罗牌等功能于一体，支持锅巴面板配置。 |
| [agents-plugin](https://github.com/yunhai89/yunzai-agent-plugin) | [@yunhai89](https://github.com/yunhai89) | 适用于 Yunzai 的 AI Agent 插件，支持 OpenAI/Anthropic 双协议多模型切换、MCP 工具桥接、技能渐进式加载、长期记忆与用户画像、多源搜索(Tavily/Exa/Perplexity/Brave/SearXNG)、米游社查询、群管工具、深度研究(#研究)与高危操作主人审批。|
| [Huitian-daily](https://github.com/OriginSXC/Huitian-daily) | [@OriginSXC](https://github.com/OriginSXC) | 回天日报聚合插件，把 60s、番剧、摸鱼、Epic、油价、历史上的今天等多源日报拼成派蒙主题图卡。|
| [Huitian-mini](https://github.com/OriginSXC/Huitian-mini) | [@OriginSXC](https://github.com/OriginSXC) | 轻量级 Yunzai 插件合集：早报、摸鱼日历、米游社 COS、WP 抓图、随机图/视频。|
| [QQBot-Web-Adapter](https://gitee.com/wind-trace-typ/QQBot-Web-Adapter)|  [@风之迹](https://gitee.com/wind-trace-typ) | 本插件主要功能为夺舍官机发送消息，查看用户消息。 |
| [聚合图床插件(ImageBed-Plugin)](https://gitee.com/wind-trace-typ/ImageBed-Plugin)|  [@风之迹](https://gitee.com/wind-trace-typ) | 本插件提供数十款图床，配合修改版的QQBot-Plugin插件可以很稳定的输出markdown图片，也可主动调用特定图床获取图片链接 |
| [Lotus-Plugin](https://github.com/MOPELotus/Lotus-ReFactor/) | [@MOPELotus](https://github.com/MOPELotus/) | 【已重构，请使用新库】提供完整的多通行证绑定、米游社社区/游戏自动签到、过码链路、最新最全的 Nanoka 图鉴/深渊详情查询等功能。 |
| [今日小猪(rollpig-plugin)](https://github.com/ZuBeri05/rollpig-plugin) | [@ZuBeri05](https://github.com/ZuBeri05) | 可以每日抽取专属小猪性格、从 PigHub 随机获取猪猪图片、以及搜索特定猪猪的功能。 |
| [宝塔插件(BTPanel-Plugin)](../../../../../yll14/btpanel-plugin) | [@yll14](../../../../../yll14) | 宝塔面板运维插件，支持系统状态、网站、数据库、计划任务等管理。 |
| [guess-plugin](https://github.com/Small-JiaJia/guess-plugin) | [@小佳佳](https://github.com/Small-JiaJia) | 猜角色类插件，支持头像、全身立绘、命座、天赋等多种不同类型的猜图模式，玩法丰富多样。|
| [桌游查询插件(yunzai-bgg-plugin)](https://github.com/fsqhn/yunzai-bgg-plugin) | [@fsqhn](https://github.com/fsqhn) | 桌游信息查询插件，支持通过中文名智能搜索桌游，获取 BGG / 集石 的详细数据，并支持 AI 智能翻译与多搜索引擎聚合。|
| [Hapi-connector-plugin](https://github.com/AIGC-Yunzai/hapi_connector-plugin) | [@misaka20002](https://github.com/misaka20002) [@127Wzc](https://github.com/127Wzc) | 连接 HAPI 后端，通过聊天窗口远程查看、切换、创建和管理 Claude Code / Codex 等的 AI 会话。 |
| [Napcat_GL-plugin](https://github.com/zhisiluo/Napcat_GL) | [@zhisiluo](https://github.com/zhisiluo) | 通过 SSH 连接到多台远程服务器，统一管理多个 NapCat 实例，支持账号创建、配置修改、备份恢复等全套操作。 |
| [group-daily-analysis](https://github.com/NotIvny/yunzai_qq_group_daily_analysis) | [@NotIvny](https://github.com/NotIvny) | astrbot_plugin_qq_group_daily_analysis插件的Yunzai版本，通过 LLM 分析群聊消息，生成包含话题、用户称号、金句、聊天质量评估的可视化日报图片。|
| [qq音乐插件(qqmusic-plugin)](https://github.com/zaras123/qqmusic-plugin) | [@ZaraS](https://github.com/zaras123) | Yunzai 的 qq音乐插件，支持解析、点播、排行榜等|
| [魔族陌插件（Mozu-Plugin）](https://github.com/MozuGit/Mozu-Plugin) | [@MozuGit](https://github.com/MozuGit) | 适用于TRSS-Yunzai的插件，主要功能有修仙、伪造聊天、发言统计等 |
| [Git-Plugin](https://github.com/QingYingX-Bot/Git-Plugin) | [@QingYingX](https://github.com/QingYingX) | Yunzai 的 Git 仓库助手，支持 GitHub、Gitee、GitCode、Gitea 四个平台。|
| [官机全局按钮替换](https://gitee.com/wind-trace-typ/replaceButton-plugin)|  [@风之迹](https://gitee.com/wind-trace-typ) | 本插件主要用于trss官机按钮的替换，可根据拦截规则拦截对应指令的响应，然后替换里面的按钮为你自己设计的按钮 |
| [双管乐 · api插件(NCM-plugin)](https://github.com/sarsxe/NCM-plugin) | [sarsxe](https://github.com/sarsxe) | 简易方便的本地api，安装后重启即可使用用，可在解析插件上等配置使用。|
| [CS开箱模拟插件(cs-opener-plugin)](https://github.com/Cat-bl/cs-opener-plugin) | [@Cat-bl](https://github.com/Cat-bl) | 适用于Yunzai bot的cs开箱模拟插件，本地代码真实渲染，视频格式发送结果。|
| [群聊ai对话插件(bl-chat-plugin)](https://github.com/Cat-bl/bl-chat-plugin) | [@Cat-bl](https://github.com/Cat-bl) | 适用于Trss yunzai+napcat的ai对话插件，支持本地工具调用，自定义本地工具，mcp服务配置等。|
| [谁是卧底插件(undercover-plugin)](https://github.com/Cat-bl/undercover-plugin) | [@Cat-bl](https://github.com/Cat-bl) | 基于 Trss-Yunzai 的谁是卧底游戏插件，支持大模型动态出词（OpenAI兼容接口）、连通性预检、平票 PK 加赛、超时自动推进，群内 4~12 人对战。|
| [海龟汤插件(soupbubble-plugin)](https://github.com/Cat-bl/soupbubble-plugin) | [@Cat-bl](https://github.com/Cat-bl) | 基于 Trss-Yunzai 的海龟汤（情境猜谜）游戏插件，AI 生成谜题并担任裁判。|
| [Lofter-Plugin](https://github.com/WindDrift/Lofter-Plugin) | [@WindDrift](https://github.com/WindDrift) | 适用于 Yunzai-Bot v3 和 TRSS-Yunzai 的 Lofter 博文解析插件。 |
| [Classtable（课表插件）](https://github.com/Pimeng/classtable) | [@Pimeng](https://github.com/Pimeng) | Miao-Yunzai 机器人课程表插件 |
| [课程表插件（Yunzai-Schedule-Plugin）](https://github.com/Temmie0125/Yunzai-Schedule-Plugin) | [@Temmie](https://github.com/Temmie0125) | 一个功能全面的课程表插件，支持口令/文件导入课表、查看群友的上课情况、自由查询个人课表、并支持推送次日课表、开启翘课模式。内置一套课表显示主题，支持渲染精美的图片。代码已重构，支持自由进行配置，详情请查看插件页面 |
| [lolomi-calc](https://gitee.com/land-route_lu/lolomi-calc) | [@land-route_lu](https://gitee.com/land-route_lu) | 复用梁氏框架，仅保留原神角色计算。 |
| [微信个人号适配器（TRSS-WeChat-OC-Plugin）](https://github.com/AIGC-Yunzai/TRSS-WeChat-OC-Plugin) | [@ethan42nd](https://github.com/ethan42nd) [@misaka20002](https://github.com/misaka20002) | TRSS-Yunzai 的微信个人号适配器插件，接入微信ClawBot接口。 |
| [书籍角色文本图鉴（bookdex-plugin）](https://github.com/KexinyingLife/bookdex-plugin) | [@KexinyingLife](https://github.com/KexinyingLife) | 原神书籍、角色故事、圣遗物、武器故事的文本检索与阅读插件，支持统一更新与搜索，首次使用请先执行 #统一更新 全量拉取数据。 |
| [daily-Plugin](https://gitee.com/yll14/daily-plugin) | [@桉南](https：//gitee.com/yll14) | xingluo-plugin（星落插件）复活版，仅保留了热榜功能 |
| [黑名单插件（yunzai-blacklist-plugin）](https://github.com/Sakura1618/yunzai-blacklist-plugin) | [@Sakura1618](https://github.com/Sakura1618) | 黑名单/授权管理插件，支持入群自动踢黑、自检踢黑、黑名单与管理名单查询以及主人授权，并在关键操作时私聊通知主人。 |
| [wordle-plugin](https://gitee.com/qingyingxbot/wordle-plugin) | [@QingYingX](https://gitee.com/QingYingX) | 一款集合了 Wordle,Math,汉兜 的游戏插件 二改插件：) |
| [每日运势（Daily-Attendance-plugin）](https://gitee.com/qingyingxbot/Daily-Attendance-plugin) | [@QingYingX](https://gitee.com/QingYingX) | 每日运势... |
| [group-insight](https://github.com/KBVsent/group-insight) | [@KBVsent](https://github.com/KBVsent) | 群聊洞见插件，可以定时或者手动生成群聊天记录的总结报告，并以精美卡片形式展示，词云功能，增强版的谁艾特我查询功能 |
| [voicevox-plugin](https://github.com/KBVsent/voicevox-plugin) | [@KBVsent](https://github.com/KBVsent) | 俊达萌等VoiceVox角色语音生成插件，支持输入为中文，日语 |
| [crystelf-plugin](https://github.com/Jerryplusy/crystelf-plugin) | [@Jerryplusy](https://github.com/Jerryplusy) | 多功能辅助插件:早报,手性碳验证,早晚安,加群欢迎词,晶灵智能等 |
| [xhh](https://gitee.com/this_e/xhh) | [@this_e](https://gitee.com/this_e) | 提供一些小功能：原神每日委托是否有成就，原神和崩铁的卡池信息，获取B站视频评论区，米游社视频播报等 |
| [群聊插件](https://gitee.com/mcat0/qunliao-plugin) | [@mCat猫客](https://gitee.com/mcat0) | 一个集成化的 Yunzai-Bot 插件，将 12 个常用群聊功能一站式整合。适配锅巴面板，所有功能均可使用锅巴面板进行全部配置，配置立即生效 |
| [mCat-ac](https://gitlab.com/mCat0/mcat-ac) | [@mCat猫客](https://gitee.com/mcat0) | 原神成就录入、查漏，内容可视化反馈 |
| [wordle-plugin](https://github.com/Pimeng/wordle-plugin) | [@Pimeng](https://github.com/Pimeng) | Wordle猜词 For Yunzai-Bot |
| [sakura-plugin](https://github.com/suzuka-suzuka/sakura-plugin) | [@suzuka-suzuka](https://github.com/suzuka-suzuka) | 集成了 AI 聊天、图片获取、群聊管理、飞行棋游戏等多种功能 |
| [dg-lab-russian-roulette-plugin](https://github.com/admilkjs/dg-lab-russian-roulette-plugin/) | [@Admilk](https://github.com/admilkk) | 提供郊狼论盘渎的功能,中枪后被电击 |
| [次元小镇（CYXZ-Plugin）](https://github.com/xiaotian2333/cyxz-plugin) | [xiaotian2333](https://github.com/xiaotian2333) | 抓取次元小镇的各类图片的插件 |
| [戳戳榜插件 (Poke-plugin)](https://gitee.com/qingyingxbot/Poke-plugin) | [@QingYingX](https://gitee.com/QingYingX) | 一款提供统计戳一戳的插件 |
| [GamePush-plugin](https://github.com/rainbowwarmth/GamePush-Plugin) | [rainbowwarmth](https://gitee.com/rainbowwarmth) | 实时监控游戏版本更新，用于检测原神、星铁、绝区零、崩坏3、鸣潮游戏版本更新状态的插件 |
| [公告插件 (Notice-plugin)](https://gitee.com/qingyingxbot/Notice-plugin) | [@QingYingX](https://gitee.com/QingYingX) | 一款提供群发公告功能的插件 |
| [Hack-Plugin](https://github.com/admilkjs/hack-plugin) | [@Admilk](https://gitee.com/adrae) | 为TRSS-Yunzai,Miao-Yunzai提供发送`raw`消息的能力 |
| [NapCat-Adapter](https://gitee.com/qiannqq/napcat-adapter) | [@千奈千祁](https://gitee.com/qiannqq) | 兼容Miao-Yunzai的NapCat.OneBot适配器 |
| [GroupEntry_Plugin](https://github.com/A1Panda/GroupEntry_Plugin) | [@A1_Panda](https://github.com/A1Panda) | 一款强大的群管理插件持续更新中。。。 |
| [Xtower-Plugin](https://gitee.com/sczr/Xtower-Plugin) | [@弦塔](https://gitee.com/sczr) | 零碎的JS功能实现，目前包括：随机歌词，聪明Bingo，以及测试中的谁是卧底与狼人杀功能等等 |
| [Chat-plugin](https://gitee.com/HDTianRu/Chat-plugin) | [@天如](https://gitee.com/HDTianRu) | 一款使用OpenAI接口的AI伪人聊天插件，功能配置简洁 |
| [Napcat管理插件 (Napcat_Plugin)](https://github.com/A1Panda/Napcat_Plugin) | [@A1_Panda](https://github.com/A1Panda) | 支持通过ssh远程管理Napcat |
| [TJ插件 (Yunzai-TomyJan-Plugin)](https://github.com/TomyJan/Yunzai-TomyJan-Plugin) | [@TomyJan](https://github.com/TomyJan) | 目前仅有禁漫天堂下载功能 |
| [综合插件 (juhkff-plugin)](https://gitee.com/juhkff/juhkff-plugin) | [@扎克芙芙](https://github.com/juhkff) | 主动回复群聊、表情偷取、日报推送等综合功能插件 |
| [不羡仙插件 (BXX-plugin)](https://gitee.com/muoan/BXX-plugin) | [@墨安](https://github.com/Muoan) | 提供站长网络服务·及其娱乐/查询/控制功能 |
| [Mcsmanager管理插件(mcsmanager-plugin)](https://github.com/A1Panda/mcsmanager-plugin) | [ @A1_Panda ](https://github.com/A1Panda) | 基于 Yunzai-Bot v3 的 MCSManager 服务器管理插件，提供完整的远程控制和监控功能 |
| [San插件(San-plugin)](https://gitee.com/San-luo/San-plugin) | [@san-luo](https://gitee.com/San-luo) | 拓展了云崽原有的表情添加功能,以及一些小功能 |
| [MEMZ插件(memz-plugin)](https://github.com/MEMLTS/memz-plugin) | [@memzjs](https://github.com/MEMLTS) | 提供了一些web工具等 |
| [Pixiv插件(pixiv-plugin)](https://github.com/admilkjs/pixiv-plugin) | [@Admilk](https://gitee.com/adrae) | pixiv解析,禁漫天堂下载功能 |
| [Ad插件(ad-plugin)](https://gitee.com/adrae/ad-plugin) | [@Admilk](https://gitee.com/adrae) | 实用功能 |
| [steam插件 (steam-plugin)](https://github.com/XasYer/steam-plugin) | [@小叶](https://github.com/XasYer) | 提供steam相关功能, 如好友状态播报 查看库存 愿望单 搜索 等 |
| [SF-插件 (siliconflow-plugin)](https://github.com/AIGC-Yunzai/siliconflow-plugin) | [@Misaka20002](https://github.com/Misaka20002) [@syfantasy](https://github.com/syfantasy) [@eggacheb](https://github.com/eggacheb) | 可免费使用 FLUX、SD、MJ 等绘图、免费gemini对话/画图、语音合成，还有抖音、b站视频解析、自动打招呼、表情包偷取发送等 |
| [小叶面板 (YePanel)](https://github.com/XasYer/YePanel) | [@小叶](https://github.com/XasYer) | 提供web管理面板 |
| [鹿管插件 (yunzai-plugin-deer-pipe)](https://gitee.com/kyrzy0416/yunzai-plugin-deer-pipe) | [@zhiyu](https://gitee.com/kyrzy0416) | 一个鹿管签到小插件，纯净、轻量、有且仅有一个每月鹿管签到功能 |
| [文本语音合成(yunzai-fish-speech-plugin)](https://github.com/oldcitynight/yunzai-fish-speech-plugin) | [@oldcitynight](https://github.com/oldcitynight) [@fishaudio](https://github.com/fishaudio) | 本地或远程文本语音合成，支持从任意音源即时学习并推理合成语音，目前处于早期开发阶段。<br> **注意：因 Gitee Reward 无法关闭，本项目无 Gitee 镜像。此外使用前请详细阅读 README 中的声明部分。** |
| [小微插件(micro-plugin)](https://github.com/V2233/micro-plugin)  | [@Smallv](https://github.com/V2233)  | Yunzai开发管理面板，可在线生成简易插件、编辑图片、仿真QQ沙盒测试、数据库管理、文件管理、代码编辑、配置编辑、onebot连接、终端ssh连接等，详情见[文档](https://v2233.github.io/zh/)  |
| [DIY帮助插件(help-plugin)](https://gitcode.com/T060925ZX/help-plugin)  | [@饺子](https://github.com/T060925ZX)  | 提供美化帮助菜单，支持DIY，可一键同步喵喵帮助  |
| [喵喵扩展插件(ark-plugin)](https://github.com/NotIvny/ark-plugin)  | [@NotIvny](https://github.com/NotIvny)  | 为喵喵插件提供总排名、排名统计、独立群设置、帮助图扩展等功能，同时提供文件备份、修改插件优先级等功能。  |
| [优纪插件(yuki-plugin)](https://gitee.com/snowtafir/yuki-plugin)  | [@snowtafir](https://github.com/snowtafir) | 一个适用于 Yunzai (Miao/Trss/JS) 系列机器人框架 的B站动态、微博动态订阅推送和B站视频链接解析的插件 |
| [更好的远程命令插件(better-rc)](https://gitee.com/Vremq_vperyod/better-rc) | [  @Vremq_vperyod ](https://gitee.com/Vremq_vperyod)| 交互式远程命令执行与定时任务 |
| [奥林匹克插件(Olympic-plugin)](https://gitee.com/xiaomifan233/olympic-plugin) | [ @小米饭](https://gitee.com/xiaomifan233)| 提供有关巴黎奥运会的一些查询功能 |
| [DF插件(DF-Plugin)](https://github.com/DenFengLai/DF-Plugin) | [@等风来](https://gitee.com/DengFengLai-F) | 提供了用户联系主人、Git仓库更新推送到群聊、随机表情包戳一戳、随机图片、图片自动添加外显等功能，推荐使用[锅巴插件](https://gitee.com/guoba-yunzai/guoba-plugin)进行配置。 |
| [郊狼控制插件(dg-play-plugin)](https://gitee.com/adrae/dg-lab-play-plugin) | [@Admilk](https://gitee.com/adrae/) | 一种控制插件，正常人一般用不上 |
| [AIR插件(AIR-plugin)](https://github.com/lengxi-root/air-plugin) | [@冷曦](https://gitee.com/lengxihddj/) [@TS沂沨](https://gitee.com/Ts-yf/) | 主要适配官方机器人，提供伊蕾娜图片，智能体聊天，全局转ark等功能 |
| [喵宇插件(miaoyu-plugin)](https://gitee.com/kongkongjiang/miaoyu-plugin) | [@小狐狸空空酱](https://gitee.com/kongkongjiang) | 提供云崽的b站抖音查询功能需要搭配Miaoyuapi本地版使用 |
| [蛋蛋插件(egg-plugin)](https://gitee.com/fantasy-hx/egg-plugin) | [@Fantasy](https://gitee.com/fantasy-hx) | 一键换头插件(一键地球，一键@，一键...未来会支持更多快捷一键换头，方便制作表情包) |
| [推送插件(bililivePush-plugin)](https://gitee.com/HDTianRu/bililivePush-plugin) | [@天如](https://gitee.com/HDTianRu) | 简洁易用的b站直播推送插件，代码结构简洁 |
| [以图搜图插件(imgS-plugin)](https://github.com/erzaozi/imgS-plugin) | [@二枣子](https://github.com/erzaozi) [@0卡苏打水](https://github.com/CikeyQi) | 能以图搜插画、搜动漫角色、搜番剧、搜Coser、搜本子的聚合以图搜图插件 |
| [SunoAI插件(sunoai-plugin)](https://github.com/erzaozi/sunoai-plugin) | [@二枣子](https://github.com/erzaozi) [@0卡苏打水](https://github.com/CikeyQi) | 一个AI作曲插件，使用 [SunoAI](https://www.suno.ai/) 接口，实现在QQ内使用 SunoAI V3 生成音乐 |
| [在线语音合成插件(vits-plugin)](https://github.com/erzaozi/vits-plugin) | [@二枣子](https://github.com/erzaozi) [@0卡苏打水](https://github.com/CikeyQi) | 在线VITS插件，免部署，使用网络上各种各样的在线接口 |
| [猫猫状态插件(neko-status-plugin)](https://github.com/erzaozi/neko-status-plugin) | [@二枣子](https://github.com/erzaozi) [@0卡苏打水](https://github.com/CikeyQi) | 可爱的服务器状态查看插件喵~ |
| [群管插件（group-plugin）](https://gitee.com/clarlotte/group-plugin) | [@Clarlotte](https://gitee.com/clarlotte) | 群管插件，功能写的很杂，部分功能bug，请多多包涵 |
| [鸢尾花插件(logier-plugin)](https://gitee.com/logier/logier-plugins) | [@logier](https://gitee.com/logier) | 表情包仓库、运势算卦、AI塔罗牌、资讯推送 |
| [GPTI插件(gpti-plugin)](https://github.com/CikeyQi/gpti-plugin) | [@0卡苏打水](https://github.com/CikeyQi) | 一个GPT插件，简化了GPT模型的交互，无需令牌来访问GPT |
| [米家插件(mijia-plugin)](https://github.com/CikeyQi/mijia-plugin) | [@0卡苏打水](https://github.com/CikeyQi) | 米家插件，在任何地方控制家中米家生态设备 |
| [NovelAI绘图插件(nai-plugin)](https://github.com/CikeyQi/nai-plugin) | [@0卡苏打水](https://github.com/CikeyQi)  [@二枣子](https://github.com/erzaozi) | 再一个AI绘图插件，使用 [NovelAI](https://novelai.net/) 接口，实现在QQ内使用 nai-diffusion-3 生成图片 |
| [沙雕插件(tg-plugin)](https://gitee.com/misakime/tg-plugin.git) | [@misakime](https://gitee.com/misakime) | 自动推送沙雕图和新番消息的插件|
| [风插件(wind-plugin)](https://gitee.com/wind-trace-typ/wind-plugin) | [@风の迹](https://gitee.com/wind-trace-typ) | 各大平台热搜榜单，搜索菜谱等功能，还附带轻量的修炼小游戏(适合大群，不会因为游戏功能太多导致刷屏)，更多其他功能仍在咕咕咕 |
| [名字插件(mz-plugin)](https://gitee.com/xyb12345678qwe/mz-plugin-alemon) | [@名字](https://gitee.com/xyb12345678qwe) | 一些丰富的小功能 |
| [互动插件(Gi-plugin)](https://gitee.com/qiannqq/Gi-plugin) | [@千奈千祁](https://gitee.com/qiannqq) | Yunzai娱乐性扩展插件，包含漂流瓶、每日随机幸运值、模拟高考查分、群历史文献、钓鱼小游戏等娱乐功能 |
| [重置版千羽插件(reset-qianyu-plugin)](https://gitee.com/think-first-sxs/reset-qianyu-plugin) | [@think-first-sxs](https://gitee.com/think-first-sxs)   | 对千羽插件进行重置，优化功能，一个咕咕咕插件 |
| [Xs-plugin](https://gitee.com/hsxfk/Xs-plugin) | [@黄色小方块](https://gitee.com/hsxfk) | 提供动漫语音合成，王者荣耀战力查询，公共签名api以及个人api检测功能。 还有一些简单的娱乐功能 |
| [违规图片监听插件(nsfwjs-plugin)](https://github.com/CikeyQi/nsfwjs-plugin) | [@0卡苏打水](https://github.com/CikeyQi)  [@二枣子](https://github.com/erzaozi) | 基于本地的免费违规图片监听插件，得益于NSFWJS，检测速度极快。使用TensorFlow，低配置服务器也能流畅运行 |
| [Midjourney绘图插件(mj-plugin)](https://github.com/ap-plugin/mj-plugin) | [@0卡苏打水](https://github.com/CikeyQi)  [@二枣子](https://github.com/erzaozi) | 又一个AI绘图插件，使用 [Midjourney](https://www.midjourney.com/) 接口，实现在QQ内使用Midjourney生成图片 |
|[无用插件 (Useless-Plugin)](https://gitee.com/SmallK111407/useless-plugin) | [@曉K](https://gitee.com/SmallK111407) | 提供通过云崽随机发送云崽圈子一些人不寻常、逆天、乐子、搞笑、有趣等等的发言的功能 |
|[天如插件 (TianRu-plugin)](https://gitee.com/HDTianRu/TianRu-plugin)|[@天如](https://github.com/HDTianRu) |获取"提瓦特小助手"抽卡记录，执行各种语言代码，模拟指定QQ执行指令，生成二维码，将数字变成114514组合的恶臭数字....等各种小功能|
| [面板插件 (panel-plugin)](https://gitee.com/yunzai-panel/README) | [@硫酸钡Barite](../../../../CUZNIL) | 对[喵喵插件](https://gitee.com/yoimiya-kokomi/miao-plugin)的面板数据提供操作：转换旧版圣遗物格式、适配[Gspanel](https://github.com/monsterxcn/nonebot-plugin-gspanel)、备份面板 |
| [清凉插件 (ql-plugin)](https://gitee.com/xwy231321/ql-plugin) | [@xwy](https://gitee.com/xwy231321) | 随机二三次元图片，含限制级，清凉图插件重构版 |
| [KKP插件(kkp-plugin)](https://gitee.com/dungeonmaster/kkp-plugin) | [@所有二刺螈都得死](https://gitee.com/dungeonmaster) | 看看P站图和23次元蛇图和其他小功能 |
| [云•冰祈 (Cloud_Icepray)](https://gitee.com/koinori/Icepray) | [@koinori](https://gitee.com/koinori) | 搭建于云端，集娱乐于管理功能于一身的轻量化插件 |
| [鳄梨插件 (Avocado-Plugin)](https://github.com/Qz-Sean/avocado-plugin) | [@Qz-Sean](https://github.com/Qz-Sean) | 支持查询热映电影信息、天气查询、md渲染、灵活的网页预览与翻译、只为一个人疯狂(发癫)、抽象的指令规则|
| [ws插件(ws-plugin)](https://gitee.com/xiaoye12123/ws-plugin)| [@小叶](https://gitee.com/xiaoye12123) | 提供了云崽通过ws连接onebot标准的机器人 |
| [文案插件(wenan-plugin)](https://gitee.com/white-night-fox/wenan-plugin)| [@白夜狐狸](https://gitee.com/white-night-fox/projects)|提供了云崽回复类文案 |
| [牛牛大作战Beta(impart-pro-plugin)](https://gitee.com/sumght/impart-pro-plugin)| [@sumght](https://gitee.com/sumght) | 牛牛大作战先行测试，男人之间细说的互动玩法(原impart插件) |
| [阿尔萌插件 (armoe-plugin)](https://gitee.com/armoe-project/armoe-plugin)| [@真心](https://github.com/RealHeart) | 提供R6战绩查询、KOOK在线查询等功能|
| [阴天插件（Y-Tian-Plugin）](https://gitee.com/wan13877501248/y-tian-plugin)|[@Hello World](https://gitee.com/wan13877501248)  [@yuanpluss](https://gitee.com/yuanpluss)|**[插件自助文档](https://doc.yuanplus.chat/)**|
| [ChatGLM的api插件](https://gitee.com/394911284/chatztc) | [@蓝蓝的青金石](https://gitee.com/394911284) | 这是一个对接ChatGLM的聊天api的云崽bot插件 |
| [AFanSKyQs插件（FanSky_Qs）](https://github.com/AFanSKyQs/FanSky_Qs) | [@AFanSKyQs](https://github.com/AFanSKyQs) |提瓦特小助手功能实现(队伍伤害等)、[打卡×魔晶系统]、OpenAI多模型拓展、票房查询、各图包整合收录触发等...|
| [小雪插件 (XiaoXuePlugin)](https://gitee.com/XueWerY/XiaoXuePlugin) | [@XueWerY](https://gitee.com/XueWerY) | 让bot变得人性化，提升用户和bot的交互体验，提供bot更多的管理，提供更多的依赖库，拓展新功能效率高 |
| [R插件 (rconsole-plugin)](https://gitee.com/kyrzy0416/rconsole-plugin) | [@zhiyu](https://gitee.com/kyrzy0416) | 专门为朋友们写的Yunzai-Bot插件，专注图片分享和生活的插件！ |
| [WeLM对话插件 (WeLM-plugin)](https://github.com/JD1433223/WeLM-plugin) | [@JD](https://gitee.com/jd66666) [@兰罗摩](https://gitee.com/Arama_admin) [@书辞千楪](https://gitee.com/shuciqianye) | 提供个性ai问答、提问和续写(chatgpt下下下位替代)功能 |
| [枫叶插件 (hs-qiqi-Plugin)](https://gitee.com/kesally/hs-qiqi-cv-plugin) | [@Kesally](https://gitee.com/kesally)  [@七七](https://gitee.com/fengyeplugin) | 提供多个AI对话，名片自动绑定uid，坤图，睡眠时间等有趣且实用的娱乐小功能 |
| [Stable Diffusion绘图插件 (ap-plugin)](https://github.com/ap-plugin/ap-plugin)     | [@渔火Arcadia](https://gitee.com/yhArcadia) [@0卡苏打水](https://github.com/CikeyQi)  | 一个AI绘图插件，使用 [Stable Diffusion](https://github.com/AUTOMATIC1111/stable-diffusion-webui) 接口，实现在QQ内使用 Stable Diffusion 生成图片|
| [小叶插件 (xiaoye-plugin)](https://gitee.com/xiaoye12123/xiaoye-plugin)     | [@小叶](https://gitee.com/xiaoye12123) | 模拟刷圣遗物和强化，可自定义概率 |
| [自动化插件 (auto-plugin)](https://github.com/Nwflower/auto-plugin) | [@听语惊花](https://github.com/Nwflower/) | 原神倒计时、自动发说说...可能是史上最强大的群名片更新插件。另外还提供了一些自动化小功能。 |
| [ChаtGPT问答插件（chаtgpt-plugin）](https://github.com/ikechan8370/chatgpt-plugin) | [@ikechan8370](https://github.com/ikechan8370) | ChаtGPT问答插件 |
| [榴莲插件 (liulian-plugin)](https://gitee.com/huifeidemangguomao/liulian-plugin) |[@会飞的芒果猫](https://gitee.com/huifeidemangguomao) [@萧枘](https://gitee.com/xiaoxiaorurui) | 提供**B站推送**、**热搜**推送/查询（支持的平台：微博、知乎、百度、抖音、B站、CSDN、少数派）、原神地下地图、插件管理等一些拓展功能及原神/星铁/绝区零/异环/鸣潮**猜角色**、**娶群友**、**表情制作**、**随机表情**、**星座运势**、**每日单词**、**话痨统计**、**天气预报（查询）**、**多群广播消息**等群聊（娱乐）功能，未来还会长期集成（继承）维护更多功能，欢迎随时反馈问题/想要的功能（通过issues/私信/邮箱/群聊等方式都可以） |
| [止水插件 (zhishui-plugin)](https://gitee.com/fjcq/zhishui-plugin) | [@止水](https://gitee.com/fjcq) | 打造的多功能娱乐扩展插件，集成了**搜剧**、**AI对话**和**乐器演奏**三大核心功能。插件支持多资源站点切换、AI角色自定义、语音互动、乐器简谱演奏等丰富玩法，满足群聊娱乐、智能对话和音乐创作等多样需求。 |
| [娱乐插件(Recreation-plugin)](https://github.com/QiuLing0/recreation-plugin) | [@QiuLing0](https://github.com/QiuLing0) | 基于YunzaiV3.0版本衍生娱乐插件，插件将不断集成娱乐工具 |
| [Python插件 (py-plugin)](https://gitee.com/realhuhu/py-plugin) | [@realhuhu](https://gitee.com/realhuhu) | 主要提供nonebot2机器人服务|
| [AI语音本地生成 (vits_yunzai_plugin)](https://gitee.com/sumght/vits_yunzai_plugin) | [@sumght-z](https://github.com/sumght-z) | 基于vits本地生成原神/崩三语音 [生成效果演示](https://www.bilibili.com/video/BV1ke4y1p7qq)|
| [TRSS 插件 (TRSS-Plugin)](https://Yunzai.TRSS.me) | [@时雨🌌星空](../../../../TimeRainStarSky) | 图片修复、图片背景去除、原神语音合成、系统信息、二维码生成、米哈游登录、Markdown、代码高亮、远程命令、文件操作、云盘操作 |
| [windoge-plugin](https://github.com/gxy12345/windoge-plugin) | [@gxy12345](https://github.com/gxy12345) | **【注意：该插件没有Gitee镜像】**提供一些**国际服**便捷功能，以及继续维护参考面板数据 |
| [小飞插件 (xiaofei-plugin)](https://gitee.com/xfdown/xiaofei-plugin) | [@小飞](https://gitee.com/xfdown) | 多选点歌、天气查询、原神注册时间查询 |
| [l-plugin](https://github.com/liuly0322/l-plugin) | [@liuly0322](https://github.com/liuly0322) | 塔罗牌，抽签，骰子，今天吃什么，tex图片等 |
| [土块插件（QQ频道版） (earth-k-plugin)](https://gitee.com/diqiushengwu/earth-k-plugin) |  [@地球生物](https://gitee.com/diqiushengwu) [@曉K](https://gitee.com/SmallK111407) | 适用于QQ频道的土块插件，功能同下，详见插件帮助 |
| [麟插件 (lin-plugin)](https://gitee.com/go-farther-and-farther/lin-plugin) | [@越追越远](https://gitee.com/go-farther-and-farther) | ai接口以及配置了相关设置的功能，全局点赞、复读打断等智能化工具，发送日志文件，一些查询功能等工具 |
| [碎月插件 (suiyue)](https://gitee.com/Acceleratorsky/suiyue)|[@碎月](https://gitee.com/Acceleratorsky) | [此插件已跑路，戳我前往喵崽维护版](https://gitee.com/SmallK111407/suiyue)疫情，清晰度提升，搜番，搜磁力，疯狂星期四，计算器 |
| [闲心插件 (xianxin-plugin)](https://gitee.com/xianxincoder/xianxin-plugin) |[@闲心](https://gitee.com/xianxincoder) |是一个集米游社cos、米游社wiki攻略、B站up动态推送(支持长图模式)、神秘指令、群战小游戏、五子棋、21点等功能的插件 [喵崽版点我](https://gitee.com/masuzuillust/xianxin-plugin)|
| [闲心插件trss分支 (trss-xianxin-plugin)](https://gitee.com/snowtafir/xianxin-plugin) |[@闲心](https://gitee.com/xianxincoder) [@snowtafir](https://gitee.com/snowtafir) |B站推送、微博推送、米游社(原神/星穹铁道：cos、wiki、攻略)、神秘指令、群战小游戏、五子棋、21点等 功能的拓展插件。基于 [xianxin-plugin](https://gitee.com/xianxincoder/xianxin-plugin)  维护的trss分支。当前适配 TRSS-Yunzai、Miao-Yunzai。部分功能不可用。已停止维护|
| [白纸插件 (zhi-plugin)](https://github.com/HeadmasterTan/zhi-plugin)    | [@HeadmasterTan](https://github.com/HeadmasterTan) | 提供B站动态推送。优化云崽的“添加”功能，可在同一触发词下添加多个回复 |
| [成就插件 (achievements-plugin)](https://gitee.com/zolay-poi/achievements-plugin) | [@zolay-poi](https://gitee.com/zolay-poi) | 提供成就查漏、成就搜索等功能 |
| [抽卡插件 (flower-plugin)](https://github.com/Nwflower/flower-plugin) | [@听语惊花](https://github.com/Nwflower/) | 百连、单抽、文字狱、转生、隐形拉黑等 |
<!-- 请不要在此处添加行，请在此表格顶部添加 -->

