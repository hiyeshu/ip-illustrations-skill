# ip-illustrations/
> L2 | 父级: /Users/gaoding/Desktop/ip-illustrations-skill/CLAUDE.md

成员清单
CLAUDE.md: 本文件，ip-illustrations/ 的 L2 模块地图。
SKILL.md: skill 运行入口，定义触发条件、核心流程、资源读取顺序与交付口径。
agents/: 产品 metadata 模块，暴露 openai.yaml 给 Codex UI。
assets/: 静态资产模块，承载参考图与后续可选模板，不进入默认上下文。
references/: 规则库模块，承载风格 DNA、IP 锁定、参考图登记、prompt 与 QA。

架构边界
SKILL.md 只调度，不囤知识；references/ 写规则；assets/ 放素材；agents/ 面向产品 UI。

[PROTOCOL]: 变更时更新此头部，然后检查 CLAUDE.md
