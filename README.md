# sub

Mihomo 自定义分流规则和 Subconverter 订阅转换模板。

| 文件 | 用途 |
| --- | --- |
| [PT.list](PT.list) | PT 站点域名 |
| [ProxyLite.list](ProxyLite.list) | 网站、Google 补充域名和公共 DNS 代理规则 |
| [Direct.list](Direct.list) | 直连补充规则 |
| [rule.ini](rule.ini) | Subconverter 订阅转换模板 |

Mihomo 中的 `.list` 规则使用 `behavior: classical` 和 `format: text`。AI 聚合规则使用 [MetaCubeX 的 MRS](https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/category-ai-!cn.mrs)，对应 `behavior: domain` 和 `format: mrs`。若使用 ChatGPT、Claude 和 Gemini 独立策略组，将对应规则放在聚合 AI 规则之前。

`rule.ini` 使用 MetaCubeX 的 [同源域名规则 YAML](https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/category-ai-!cn.yaml)。模板将 PT 放在直连补充之前，`hhanclub.net` 因此使用 PT 策略。
