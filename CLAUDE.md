# ip-illustrations-skill - 通用 IP 插画 Skill 骨架

<directory>
ip-illustrations/ - 可安装的 Codex Skill，负责把参考图收敛为统一 IP 插画工作流 (3子目录: agents, assets, references)
</directory>

<config>
CLAUDE.md - 本文件，项目 L1 宪法与全局地图。
.gitignore - 发布清洁规则，拒绝 macOS 与本地缓存污染仓库。
</config>

架构决策:
入口保持薄，细则下沉到 references/；参考图只放 assets/references/，不塞进提示词正文；agents/ 只放产品 UI metadata。

开发规范:
新增目录必须同步本文件；新增业务文件必须有 L3 INPUT/OUTPUT/POS 头部；每层目录不超过 8 个直接文件。

变更日志:
- 2026-06-16: 播种通用 IP 插画 skill 骨架，建立 L1/L2/L3 分形文档。
- 2026-06-16: 增加 .gitignore，发布前隔离本地系统文件与缓存。

法则: 极简·稳定·导航·版本精确
