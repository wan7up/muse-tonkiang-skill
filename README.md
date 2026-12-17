# Tonkiang 直播源采集 Skill

把 tonkiang.us 的直播源采集、去重修剪、黑名单过滤、ffprobe 验证和播放列表生成
整理成一个可复用的公开 skill 仓库。仓库只保留 tonkiang 主线脚本，是**脱敏参考实现**：
不包含任何凭据、密钥、本地配置文件、私人路径或真实黑名单。

- 想直接跑起来：看下面的[快速开始](#快速开始)。
- 想了解完整流程、cron 与已知坑：看 [`SKILL.md`](SKILL.md)。
- 想改配置：从 [`config/channels.example.json`](config/channels.example.json) 复制一份。

## 目录结构

```
.
├── SKILL.md                       # 给 agent 的操作手册（触发条件、流程、cron、已知坑）
├── README.md                      # 中文快速开始
├── LICENSE                        # MIT
├── .gitignore                     # 忽略本地配置、数据、运行产物
├── config/
│   ├── channels.example.json      # 脱敏配置示例（复制为 channels.json 后使用）
│   └── blocked_urls.txt           # 黑名单格式说明（只有注释，无真实名单）
└── scripts/
    ├── run_tonkiang_cdp.mjs       # CDP 采集 tonkiang.us → 自动合并 → 生成播放列表
    ├── extract_results.mjs        # 从页面文本 / stdin 抽取结果
    ├── merge_results.mjs          # 合并去重、30 天修剪、黑名单/排除规则、写库
    ├── generate_playlist.mjs      # ffprobe 验证选源、每频道上限、生成 tvo.m3u
    ├── stream_probe.mjs           # ffprobe / ffmpeg 稳定性 / 坏帧检测库
    └── stream_utils.mjs           # 配置、路径、CSV/JSON、频道匹配等公共函数
```

## 前置条件

- **Node.js 22+**（脚本使用内置 `fetch` 与 `WebSocket`）
- **Chrome / Chromium**（通过 CDP 采集，默认端口 `9222`）
- **ffprobe** 在系统 `PATH` 中（也可用环境变量 `FFPROBE_PATH` 指定）
- 可选：**ffmpeg**（仅开启稳定性/画面检查时需要，可用 `FFMPEG_PATH` 指定）

## 快速开始

### 1. 准备本地配置

```bash
cp config/channels.example.json config/channels.json
```

按需编辑 `config/channels.json` 里的频道、查询词、分组和每频道条数。
`config/channels.json` 已被 `.gitignore` 忽略，不会被提交。
配置里的 `ffprobePath` / `ffmpegPath` 默认是系统命令 `ffprobe` / `ffmpeg`，
从 `PATH` 查找，不写死任何本地绝对路径。

### 2. 启动带 CDP 的 Chrome

```bash
google-chrome \
  --remote-debugging-port=9222 \
  --user-data-dir=./runs/chrome-profile-9222 \
  https://tonkiang.us/m3u8.html
```

没有桌面环境时加 `--headless=new` 并保持常驻；也可以让脚本自动拉起系统 Chrome
（找不到时用 `CHROME_PATH` 指定 Chrome 可执行文件，或手动启动并加 `--no-auto-start`）。

### 3. 采集 + 合并 + 验证 + 生成播放列表

```bash
# 完整流程：所有启用频道查询词，开启 ffprobe 验证
node scripts/run_tonkiang_cdp.mjs --all --validate-streams
```

运行结束后查看：

- `tvo.m3u`：最终播放列表（每频道最多 `maxCountPerChannel` 条，示例为 6）
- `data.csv`：长期库扁平表（`Keyword,Channel,Date,URL`）
- `data/streams.json`：长期库完整记录
- `runs/<YYYY-MM-DD>.md`：本次采集/合并汇总
- `runs/latest-results.json`：原始抓取结果

### 4. 常用命令

```bash
# 先采 2 个查询词预演，不写库
node scripts/run_tonkiang_cdp.mjs --limit 2 --dry-run

# 只采单个关键词
node scripts/run_tonkiang_cdp.mjs --keyword 翡翠台 --validate-streams

# 不重新抓网页，基于现有结果重新合并（含 30 天修剪与黑名单过滤）
node scripts/merge_results.mjs --input runs/latest-results.json --validate-streams

# 不重新抓取，直接用长期库重新验证选源并生成 tvo.m3u
node scripts/generate_playlist.mjs --validate

# 限制每频道只验证前 10 个候选，避免验证时间过长
node scripts/generate_playlist.mjs --validate --probe-candidates 10

# 从保存的页面文本抽取结果
node scripts/extract_results.mjs --input runs/page.txt --keyword 翡翠台
```

## 流程说明

1. **CDP 采集**：`run_tonkiang_cdp.mjs` 用 Chrome 打开 tonkiang.us，按配置中的
   `queries` 逐个搜索，抽取网址、频道名和检测日期，写入 `runs/latest-results.json`。
2. **合并去重与修剪**：`merge_results.mjs` 按 URL 去重，应用频道排除规则，
   过滤 `config/blocked_urls.txt` 中的地址，按 `daysLimit`（默认 30 天）和
   `maxPerKeyword`（默认 20）修剪，写出 `data/streams.json` 与 `data.csv`。
3. **验证选源**：开启 `--validate-streams` 后，`generate_playlist.mjs` 用 `ffprobe`
   检查候选是否有可播放音视频流，按分辨率/日期等打分排序，每频道最多取
   `maxCountPerChannel` 条。
4. **生成产物**：写出 `tvo.m3u`（含 EPG 头、台标、分组），并写运行日志。

## 黑名单

`config/blocked_urls.txt` 仓库内只保留格式注释，**不含真实名单**。在你自己的
网络环境中实测确认不可达的源，每行一个完整 URL 追加进去，再重跑合并即可生效，
已入库的会被清理。不要直接套用他人的黑名单。

## 定时运行

cron 示例（具体路径按部署位置替换，详见 `SKILL.md`）：

```cron
SHELL=/bin/bash
PATH=/usr/local/bin:/usr/bin:/bin
0 3 * * * cd "$HOME/tonkiang-skill" && mkdir -p runs && flock -n /tmp/tonkiang-collect.lock node scripts/run_tonkiang_cdp.mjs --all --validate-streams >> runs/cron.log 2>&1
```

无桌面环境时需先有常驻的 headless Chrome 占用 9222 端口。

## 已知坑

- **云端/服务器验证通过不代表本地网络能播**：源站可能按 IP、地区、运营商或
  UA/Referer 限制，请在目标观看网络本地实测后再筛选。
- **建议本地实测建立黑名单**：按自己的网络结果维护 `config/blocked_urls.txt`，
  黑名单是精确 URL 匹配（含查询串）。
- **reCAPTCHA 与限流**：触发验证码/「查询过于频繁」/Cloudflare 时脚本会停止并
  在 `runs/` 写调试文本与截图；请等待后再试，不要高频重试或尝试绕过。
- **源站 IP 封锁**：部分源封云主机 IP 或仅限特定地区，必要时用本地网络验证；
  长期无源的频道检查黑名单、排除词和 `daysLimit`。
- **验证耗时**：`maxProbePerChannel: 0` 表示验证全部候选，建议按需设上限
  （如 `--probe-candidates 10`）；稳定性/画面检查需要额外安装 `ffmpeg`。

## 安全约定

- `config/channels.json`、`*.local.json`、`.env`、`data/`、`runs/`、`tvo.m3u`、
  `data.csv` 均已忽略，不要提交本地运行数据或凭据。
- 仓库仅包含 tonkiang 主线脚本，不包含 CatVOD / Telegram 相关脚本。

## License

[MIT](LICENSE)
