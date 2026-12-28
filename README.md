# juhe-subhub（我的自建 TVBox / 影视仓点播订阅）

> 这个仓库是从 [zhuzhuyule/juhe-subhub](https://github.com/zhuzhuyule/juhe-subhub)（MIT 协议）部署的个人版本，**每 6 小时**自动体检一次，自动剔除失效源，再生成 TVBox / FongMi / 影视仓 能直接用的配置。
>
> 它只负责「检测、筛选、拼装」订阅地址，**不存储电影和电视剧**；节目内容都来自配置里的第三方公开接口。

## 一、我的订阅地址

> 部署在 GitHub Pages，来自仓库的 `docs/` 目录。第一次部署后，Pages 需要 1～2 分钟构建。

| 用途 | 地址 | 说明 |
|---|---|---|
| **单仓配置（推荐先用这个）** | `https://azlove2021.github.io/juhe-subhub/tvbox.json` | 一份完整配置；TVBox / FongMi / OK影视 / 影视仓 都可填 |
| 多仓聚合 | `https://azlove2021.github.io/juhe-subhub/merged.json` | 给支持多仓的影视仓 / TVBox，App 里可切换不同源 |
| 多仓精选 | `https://azlove2021.github.io/juhe-subhub/merged-manual.json` | 只保留人工种子源，不受自动发现影响 |
| **点播 + 自建直播 合并版** | `https://tv.azlove2112.us.ci/tvbox-final.json` | 本仓库的 `tvbox.json` 点播 + 自建 IPTV 直播合成，**手机/TV 只填这一个就行**；京东云每 6 小时自动刷新 |
| 体检面板 | `https://azlove2021.github.io/juhe-subhub/` | 网页看每个源「最后什么时候测、是否可用、有几条结果」 |

> ⚠️ **这 3 个 `azlove2021.github.io` 链接不是都要填！** 它们是同一份点播内容的三种打包方式，**只选一个**：
> - **单仓 `tvbox.json`**：所有点播源合并成一份配置，TVBox / FongMi / OK影视 / 手机 TVBox 直接填它；
> - **多仓聚合 `merged.json` / 多仓精选 `merged-manual.json`**：给支持多仓、能在 App 里切换不同源的影视仓/TVBox 用，两者二选一；
> - 它们不是互相叠加的关系，填多了不会更全。
>
> 想要「一个地址同时包含点播 + 自建直播」的，直接用上面的 **合并版** `https://tv.azlove2112.us.ci/tvbox-final.json` 即可。

**手机 TVBox 填法（推荐合并版）**：打开 TVBox → 底部「设置」→「配置地址」→ 把合并版地址 `https://tv.azlove2112.us.ci/tvbox-final.json` 填到「请输入配置地址」→「确定」→ 回到首页等待加载。点播和直播都有，不用再单独填直播地址。

只想用仓库原始点播配置的话：填 `tvbox.json`；然后不要改配置地址，重新打开配置地址窗口，把「请输入直播地址」改成我们的直播源再保存（详见下面 FAQ）。

**影视仓 / FongMi 填法**：设置 → 配置地址 → 粘贴地址 → 确定。多仓版就填 `merged.json`。

如果电视/手机里还是旧内容：
- 把地址后面临时加上 `?t=1` 再试，例如 `https://azlove2021.github.io/juhe-subhub/tvbox.json?t=1`；
- 或者在设置里清一下 App 缓存再重新加载（影视仓有按地址缓存配置的习惯）。

### 自建直播源（京东云，已换新项目）

原来的 Guovin `iptv-api` 已经停用并删除，现在直播源由京东云上的 **`akiralereal/iptv`** 提供，地址没变：

- TXT：`https://iptv.azlove2112.us.ci/txt`
- M3U：`https://iptv.azlove2112.us.ci/interface.m3u`（旧 `/m3u` 也可）
- EPG：`https://iptv.azlove2112.us.ci/playback.xml`
- 管理后台：`https://iptv.azlove2112.us.ci/admin`（目前没设密码，不要公开分享）

它默认聚合约 2000+ 频道，包含央视、卫视、地方台、香港、澳门、国外免费频道和部分 4K（如苏州4K、CCTV4K超高清等）。**全部模块已启用**，为了在京东云小内存上稳定运行，无头浏览器并发设成了 1；频道自动刷新约 6 小时一轮。电台、Red Bull TV、百视通等模块可能因为上游变化或需要境外网络而暂时抓取失败；台湾电视公开源目前偏少，能看的以实际列表为准。

## 二、它怎么做到「自动剔除失效链接」

每次运行都是同一条流水线：

1. **同步源清单**：读取 `state/sources.json` / `state/feeds.json` 里登记的点播源。
2. **体检（`--deep`）**：检查能不能连通、配置文件能不能正常解开、里面的站点/直播/jar 结构是否完整、jar 能不能下载、点播接口有没有数据。
3. **试播（`--play`）**：从点播源里**抽一条真实视频**，验证能不能拿到播放列表和音视频流（GitHub 环境有 `ffprobe` 时会检查 h264/aac）。
4. **排序**：
   - 人工置顶 + 当前检测有效 → 最前
   - 当前检测有效 → 按顺序排
   - 人工确认但这次没测过 → 兜底留最后
   - **未验证 / 失效 → 不进入订阅**
5. **生成结果**：更新 `docs/tvbox.json`、`docs/merged.json`、`docs/merged-manual.json` 和网页面板，然后自动提交回仓库，GitHub Pages 随之刷新。

几个稳定性设计：
- **last-good-wins**：偶尔网络抖动、连不上，不直接判死，会沿用上一次的结论；避免因为 GitHub 出口网络波动把好源误删。
- 连接失败会重试；重试不行还会用 DoH 再确认一次。
- 检测结果、历史、人工设置分文件保存，自动任务不会覆盖你手改的 `state/overrides.json`。

> 小提醒：这个项目的「测速」是**可用性检测 + 真实试播**，不是测你家宽带能跑多少 MB/s。判断「这个链接还活不活、还能不能出画面」它比单纯测下载速度更有参考价值。

## 三、自动更新设置（每 6 小时）

这套部署的自动更新由两部分配合：

1. **GitHub Actions**（`.github/workflows/daily.yml`）：负责真正的体检、试播、生成订阅并提交回仓库。工作流里已经写好了 `--deep --play`，GitHub 机器上会自动安装 `ffprobe` 来验证音视频流。
2. **京东云定时器**（`/etc/cron.d/juhe-subhub-trigger`）：**每 6 小时**调用一次 GitHub API 的 `workflow_dispatch`，让上面这套 GitHub Actions 立刻再跑一轮。触发的北京时间是 **02:05 / 08:05 / 14:05 / 20:05**（GitHub 排队后一般延迟几分钟）。

> 为什么不在 GitHub 里直接把 cron 改成 6 小时？部署用的 GitHub 授权只有 `repo` 权限，没有修改 workflow 文件的 `workflow` 权限，所以用「外部定时触发 + GitHub Actions 执行」达到同样效果。真正的检测、试播、生成都在 GitHub 跑；京东云只发一个很小的触发请求。
>
> 仓库自带的工作流里还有一条每天 00:00（北京时间）的定时，所以凌晨会多跑一次，不影响使用。如果以后给 GitHub 授权补上了 workflow 权限，可以直接把 `.github/workflows/daily.yml` 里的 cron 改成 `0 */6 * * *`，然后删掉京东云定时器。

- GitHub 的定时任务通常会有几分钟到 20 分钟延迟（平台机制，不是没生效）。
- 每次运行大约 3～5 分钟；会自动把结果提交回仓库。
- 也可以在 Actions 页面点 **Run workflow** 手动立刻跑一轮。

**看它有没有跑成功**：
- Actions 页面：<https://github.com/azlove2021/juhe-subhub/actions/workflows/daily.yml>
- 最近一次运行是**绿色勾**就正常；点进去能看每一步日志。
- 体检面板：<https://azlove2021.github.io/juhe-subhub/>，看「最后检测时间」和每个源的状态。

### 想改成别的更新频率？

现在生效的是京东云上的那一行定时（北京时间）：

```cron
5 2,8,14,20 * * * root /opt/juhe-subhub/trigger.sh >> /var/log/juhe-subhub-trigger.log 2>&1
```

- 想改成每 3 小时：把 `2,8,14,20` 改成 `2,5,8,11,14,17,20,23`
- 想改成每 12 小时：把 `2,8,14,20` 改成 `2,14`
- 想彻底停掉自动更新：删掉 `/etc/cron.d/juhe-subhub-trigger` 这个文件（或注释掉那一行）

> 时间按服务器时区 **Asia/Shanghai（北京时间）**。改完等下一轮即可，不用重启任何服务。

## 四、小白最常用的三个改动

### 1. 停用某个源 / 把它顶到前面

改 `state/overrides.json`（**只有这里是你手工管理的，自动任务不会覆盖**）：

```json
{
  "http://www.饭太硬.net/tv": { "sort_order": 1, "user_ok": true },
  "https://clun.top/box.json": { "sort_order": 50 },
  "http://pandown.pro/tvbox/tvbox.json": { "enabled": false }
}
```

- `enabled: false`：停用，不检测、不进订阅；
- `sort_order`：同档位内的排序，数字越小越靠前；
- `user_ok: true`：人工确认可用，强制保留、排最前（即使这次自动检测没测通）。

### 2. 手动加一个新源

在 `state/sources.json` 末尾加一条（`id` 用当前最大值 + 1）：

```json
{
  "id": 99,
  "name": "我的新源",
  "url": "https://example.com/tvbox.json",
  "kind": "manual",
  "origin": null,
  "added_at": 1798500000
}
```

保存后等下一轮（或手动点 Run workflow）。想排序再去 `overrides.json` 加一条。

### 3. 看详细说明 / 高级用法

原作者的技术文档我保留在 [`UPSTREAM_README.md`](./UPSTREAM_README.md)，里面有：
- 源检测 L0～L4 的详细原理；
- 为什么有些源会误判、怎么排查；
- 本机常驻模式 `server.py`（每 10 分钟跑、带管理界面）；
- Docker 部署；
- 源加解密、spider jar 等高级内容。

## 五、常见问题

**Q：为什么 GitHub 上是「每 6 小时」，但我过了时间还没看到新结果？**
A：京东云到点会发触发请求，但 GitHub 排队不保证准点，延迟几分钟到 20 分钟很正常；还要等 Actions 跑完（3～5 分钟）和 GitHub Pages 重新发布（1～2 分钟）。去 Actions 页面看那次运行有没有开始。

**Q：我能直接把这个地址给 TCL 电视 / 手机 TVBox 用吗？**
A：可以。TVBox 设置 → 配置地址 → 填 `https://azlove2021.github.io/juhe-subhub/tvbox.json` → 确定。首次加载可能慢几秒。

**Q：直播源怎么配？**
A：如果用的是合并版 `https://tv.azlove2112.us.ci/tvbox-final.json`，里面已经带好直播源，不用再配。如果用原版 `tvbox.json`，直播需要单独填自建直播源：
- M3U：`https://iptv.azlove2112.us.ci/interface.m3u`
- TXT：`https://iptv.azlove2112.us.ci/txt`
- EPG：`https://iptv.azlove2112.us.ci/playback.xml`

在 TVBox 里：先把「配置地址」设为上面的 `tvbox.json` 并保存；然后**不要改配置地址**，重新打开配置地址窗口，把「直播地址」单独填成直播源地址再保存即可（只改直播地址不会把点播配置冲掉）。

**Q：点播能打开，但点进某部电影播放失败？**
A：正常。检测只能抽检每个源的一条真实线路；某个源整体可用，不代表它里面每一部片都还能播。换一个源或换一条线路试试。

**Q：GitHub Pages 在国内访问慢 / 打不开怎么办？**
A：可以临时用 jsDelivr 备份地址（有缓存，可能比 Pages 慢几小时）：
`https://cdn.jsdelivr.net/gh/azlove2021/juhe-subhub@main/docs/tvbox.json`
长期方案是把它挂到自己的域名（Cloudflare Worker / 自有服务器），地址更稳。

**Q：这些电影源能永久有效吗？**
A：不能保证。它们都是公开的第三方采集站，站长关站、域名过期、接口改版都会失效。这个项目的价值是**每 6 小时自动体检、自动剔除失效源、优先保留还活着的源**；如果上游全挂，还是需要补充新源（往 `state/sources.json` 或 `feeds.json` 里加）。

## 六、目录说明

| 路径 | 作用 |
|---|---|
| `.github/workflows/daily.yml` | GitHub Actions 工作流：体检 + 试播 + 生成订阅（本身带每日 00:00 北京时间定时） |
| `run_once.py` / `checker.py` / `merge.py` | 体检、试播、排序、生成订阅的核心脚本 |
| `state/sources.json` | 自动维护的源地址清单 |
| `state/overrides.json` | **人工**启停 / 排序 / 置顶（不会被自动覆盖） |
| `state/results.json` | 每个源最近一次体检结果 |
| `state/history.jsonl` | 历代运行摘要（保留 120 轮） |
| `docs/` | 生成的订阅文件与体检面板（GitHub Pages 发布目录） |
| `server.py` | 可选的本机常驻版（带界面，每 10 分钟检测） |
| `UPSTREAM_README.md` | 上游原版技术文档（高级用法） |

## 七、给后来人的部署备忘

1. 新建一个 **Public** 仓库（Private 仓库的 GitHub Pages 要付费，而且 TVBox 拿不到 raw 链接）。
2. 把本目录推到 `main` 分支。
3. Settings → Pages → Source 选 **Deploy from a branch**，分支 `main`，目录 `/docs`，保存。
4. 打开 Actions，允许工作流运行；打开 `.github/workflows/daily.yml` 确认内容。
5. 在 Actions 页面点一次 **Run workflow**，等待第一次体检完成（约 3～5 分钟）。
6. 打开体检面板和 `tvbox.json` 确认内容正常，再把链接填进 TVBox。
7. 想每 6 小时跑一次的，再加一个外部定时器触发 `workflow_dispatch`（本次部署放在京东云 `/etc/cron.d/juhe-subhub-trigger`）。

## 致谢与许可

- 原项目：[zhuzhuyule/juhe-subhub](https://github.com/zhuzhuyule/juhe-subhub)，MIT License。
- 本仓库是个人部署：每 6 小时由京东云定时触发 GitHub Actions，并把说明书换成了新手版。软件许可见 [`LICENSE`](./LICENSE)。
- 仅做公开订阅地址的检测与聚合，不存储、不分发任何音视频内容；点播内容来自第三方公开接口，请自行确认使用范围的合规性。
