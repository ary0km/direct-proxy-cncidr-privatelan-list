# 通用规则底表（Shadowrocket 备份）

本仓库仅存放面向 Shadowrocket 的 **纯通用、已去重清理** 规则底表快照，供个人固定版本备份与引用，不含任何个人自定义域名或访问日志。

## 文件说明

| 文件 | 条目数 | 适用策略 | 说明 |
|---|---:|---|---|
| `direct-cleaned.list` | 108,194 | `DIRECT` | 国内直连域名表。基于上游 `direct.txt` 移除过宽通用后缀（`wang`、`yun`）及部分常见遥测/统计域名（共 8 条）。 |
| `proxy-cleaned.list` | 26,679 | `PROXY` | 境外代理域名表。基于上游 `proxy.txt` 移除与 `direct.txt` 冲突的条目（含 `.cn`/`.中国`）及常见遥测域名（共 223 条）。 |
| `cncidr-cleaned.list` | 5,427 | `DIRECT,no-resolve` | 中国大陆 IP 段表（引用时建议加 `no-resolve` 以避免触发本地 DNS 解析）。经检查无保留/私有段。 |
| `crypto-cleaned.list` | 406 | `PROXY` | 加密货币 / 链上应用代理域名表。合并两份公开列表后剔除归因追踪域名、`.cn` 域名、冲突项及过宽关键词（共 13 条）。 |

> 提示：引用时建议将外链固定到本仓库的具体 commit SHA，避免内容随后续改动漂移。本仓库目前未包含局域网/私有地址规则或遥测拦截规则，使用时请根据需要自行配合对应规则集。

## 数据来源与致谢

本仓库规则摘录并清洗自以下公开开源项目，向各位原作者与维护者致以诚挚感谢：

- **[Loyalsoldier/surge-rules](https://github.com/Loyalsoldier/surge-rules)**：本仓库 `direct-cleaned.list`、`proxy-cleaned.list`、`cncidr-cleaned.list` 摘录自 commit [`eeca96bd5d163b642b0c05024442347bb6f8e720`](https://github.com/Loyalsoldier/surge-rules/commit/eeca96bd5d163b642b0c05024442347bb6f8e720)（2026-12-22 快照）。
- **[QuixoticHeart/rule-set](https://github.com/QuixoticHeart/rule-set)**：`crypto-cleaned.list` 主要来源（`ruleset/shadowrocket/crypto.list`）。
- **[MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)**：`crypto-cleaned.list` 交叉核对来源（`geo/geosite/classical/category-cryptocurrency.list`）。

如对上游项目感兴趣，请直接访问并支持原作者仓库及获取官方更新。

## 免责声明

1. **个人备份用途**：本仓库仅作为上述公开开源规则集的个人备份与格式整理快照，不代表任何上游作者立场，亦与上述项目无隶属或合作关系。
2. **版权与尊重原作者**：所有原始规则的著作权与相关权利均归各自原作者与开源社区所有；如原作者认为本仓库存在不妥或涉及侵权，请联系或提交 Issue，将在收到通知后及时调整或删除。
3. **无担保声明**：本仓库内容按“现状”（AS IS）提供，不对其完整性、准确性、时效性、可用性或适用性作任何明示或默示担保。因使用或误用本仓库规则导致的一切直接或间接后果，均由使用者自行承担。
4. **合规使用**：使用者应自行确保其网络行为与配置符合所在地法律法规及相关服务条款。
