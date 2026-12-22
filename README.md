<div align="center">
  <img src="public/icon.svg" alt="MDC-NG" width="72" height="72" />
  <h1>MDC-NG</h1>
  <p>面向 NAS 与网盘媒体库的自托管影片元数据整理工具</p>
  <p>
    <a href="https://github.com/mdc-ng/mdc-ng/releases"><img src="https://img.shields.io/github/v/release/mdc-ng/mdc-ng?label=release" alt="GitHub release" /></a>
    <a href="https://hub.docker.com/r/mdcng/mdc/tags"><img src="https://img.shields.io/docker/pulls/mdcng/mdc?color=orange" alt="Docker Pulls" /></a>
    <img src="https://img.shields.io/badge/platform-amd64%20%7C%20arm64-555" alt="Platform" />
    <a href="https://t.me/mdc_ng"><img src="https://img.shields.io/badge/Telegram-%40mdc__ng-26A5E4?logo=telegram&logoColor=white" alt="Telegram Channel" /></a>
  </p>
</div>

## 工作流概览

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/diagrams/workflow-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="public/diagrams/workflow-light.svg" />
  <img alt="MDC-NG 工作流概览" src="public/diagrams/workflow-light.svg" />
</picture>

## 核心功能

### 多源刮削与灵活整理
- 内置 20+ 刮削源，支持优先级排序、代理、冷却策略与多源编号交叉校验
- 提供硬链接、移动、复制、软链接、原地整理 5 种文件整理模式
- 支持独立本地元数据目录与 `.strm` 直接整理，减少网盘小文件写入且不触发远端拉流
- 目录监控支持本地实时监听与网盘兼容轮询，单目录可独立覆写配置，网盘延迟挂载就绪后自动接管

### 智能洗版与存量治理
- 按画质、版本与字幕维度配置优先级规则，同时适用于新片入库洗版与存量库扫描去重
- 高画质新版入库时可自动继承旧版外挂字幕，正式执行前支持「模拟试算」与「仅试运行」
- 支持「保留原数据重整理（不联网）」，调整目录或命名规则后沿用本地 NFO、标签与封面重排老库
- 删除记录前提供实盘预检，默认仅删数据库记录并提示硬链接保种风险，`.strm` 仅清理本地文件
- 洗版淘汰旧版与删除回收文件统一进入同盘回收站，过期前支持原路径或共存一键还原

### 字幕源与演员中心
- 统一管理多本地字幕目录索引、自定义 GitHub 字幕仓库与可选云端字幕源
- 支持筛出无字幕记录批量就地补全外挂字幕、更新 NFO 标签并按需重绘中文字幕水印
- 独立演员中心聚合 TMDB、Wikidata 等多源资料，支持头像锁定、内置/自定义双层别名映射与重名合并
- 支持与 Emby 双向同步演员资料与头像，并可通过 Webhook 在新片入库后增量补齐

### 图像处理、翻译与 WebUI
- 内置多引擎 AI 翻译（支持原地重译）、高清海报检索、AI 人脸识别裁剪及分辨率与中文字幕水印
- 内置可视化文件管理与手动任务批量整理，支持「增量重跑」跳过已完成项并重跑失败项
- 响应式 Web 管理界面，支持登录鉴权、明暗双主题与图片模糊保护模式

## 架构与部署

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/diagrams/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="public/diagrams/architecture-light.svg" />
  <img alt="MDC-NG 单容器架构与存储拓扑" src="public/diagrams/architecture-light.svg" />
</picture>

单容器集成 Rust 并发后端、Next.js WebUI 与 SQLite（WAL 模式），提供 `linux/amd64` 与 `linux/arm64` 双架构镜像；升级触发数据库结构迁移前自动留存压缩备份。镜像标签见 [Docker Hub](https://hub.docker.com/r/mdcng/mdc/tags)。

保存为 `docker-compose.yml`（部署前请将 `/path/to/*` 替换为宿主机真实绝对路径）：

```yaml
services:
  mdc:
    image: mdcng/mdc:latest # 生产环境也可固定具体版本，例如 mdcng/mdc:v1.43.3
    container_name: mdc
    restart: unless-stopped
    ports:
      - "9208:9208"
    environment:
      - PUID=1000
      - PGID=1000
      - UMASK=0022
      - TZ=Asia/Shanghai
      # 如需开启 WebUI 登录验证，取消下方两行注释并同时设置
      # - MDC_USERNAME=admin
      # - MDC_PASSWORD=your_strong_password
    volumes:
      - /path/to/config:/config # 配置与数据库目录，建议置于本地磁盘
      - /path/to/media:/media # 源目录与目标目录挂在同一顶层卷下可启用硬链接
      # 挂载 CloudDrive2 / rclone 等 FUSE 网盘目录时建议附加 :rslave
      # - /path/to/cloud:/cloud:rslave
```

启动后访问 `http://<宿主机IP>:9208`；如需反向代理，请使用独立域名或子域名代理至根路径 `/`。

## 反馈与更新

[Telegram 发布频道](https://t.me/mdc_ng) · [版本记录](https://github.com/mdc-ng/mdc-ng/releases) · [问题反馈](https://github.com/mdc-ng/mdc-ng/issues)

<a id="donate"></a>
## 支持项目

MDC-NG 软件本体及所有功能永久免费使用，不设付费墙、不做联网激活或授权校验，仅保留自愿打赏渠道。如果 MDC-NG 帮你省了不少整理媒体库的时间，欢迎随缘支持。打赏将用于覆盖项目高频迭代的 AI 开发与答疑算力、测试服务器等开销，也是持续演进的动力。

- **EVM（USDT / USDC / ETH · 支持 Arbitrum / Base / Optimism / Polygon / BEP20）**
  ```text
  0xb257d10a6f3f12bcaea1536de54b62774ecf2a40
  ```
- **TRON（USDT · TRC20）**
  ```text
  TAKu1aGviwGWiR9twAXpD4p7gKkBePKhAx
  ```

> 转账前请核对网络与地址；官方打赏地址仅以本仓库 README 为准。  
> 后续计划面向支持者开放抢先体验与交流群，届时凭链上转账记录核验，可留意保存交易哈希（TxHash）。

## Star History

<a href="https://www.star-history.com/?repos=mdc-ng%2Fmdc-ng&type=date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=mdc-ng/mdc-ng&type=date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=mdc-ng/mdc-ng&type=date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=mdc-ng/mdc-ng&type=date" />
  </picture>
</a>

## 官方渠道与声明

MDC-NG 唯一官方仓库为 `mdc-ng/mdc-ng`，唯一官方镜像为 `mdcng/mdc`；软件本体及所有功能永久免费使用，不设付费墙与联网授权。关于第三方非官方派生项目「MDC-NGi」的事实说明，请参阅：[公开事实说明](https://mdc-ng-notice.pages.dev/)。
