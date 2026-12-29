# The Hidden Factory · 全球工厂诞生、迁移与消亡史

本项目整理 1850–2026 年工业厂址、生产活动、经营主体与产品的历史记录。可以沿时间线查看工厂的建设、投产、扩建和关闭，也可以根据原始文件追踪生产活动从何处转移到何处。

**[下载均衡样本 ZIP（134 MB）](https://github.com/xiaoyangyyy/hidden-factory/releases/download/v2026.12.26/factory_balanced_sample.zip)** · [分包下载清单](catalog/downloads.csv) · [版本 v2026.12.26](https://github.com/xiaoyangyyy/hidden-factory/releases/tag/v2026.12.26) · [字段目录](catalog/columns.csv)

## 数据规模与口径

[合并前后统计](catalog/before_after.csv)按来源汇总。不同来源可能记录同一座工厂，以下数量不能直接当作全球唯一工厂数。

| 记录类型 | 合并后记录数 | 含义 |
| --- | ---: | --- |
| `sites` | 5,962,314 | 工业厂址 |
| `operations` | 5,952,197 | 厂址上的生产经营活动 |
| `operators` | 1,199,832 | 经营主体记录 |
| `products` | 1,120,632 | 产品记录 |
| `observations` | 20,190,947 | 来源在特定时间记录的状态 |
| `events` | 4,488,604 | 建设、生产、转移、关闭等事件 |

## 如何追踪工厂迁移

[迁移索引](catalog/transfer_index.csv)收录有明确转移证据的记录。本版有 **52 行、49 个转移组**。一次转移可能涉及多个目的地，统计转移组数时按 `transfer_group_id` 去重，研究路线时保留各目的地。

- 用 `origin_facility_name` 和 `destination_facility_name` 找到两端厂址，再看 `transfer_scope` 和 `transferred_item`，区分转移范围。
- 用 `date_precision`、`date_min` 和 `date_max` 判断时间精度，按 `proof_type` 和 `primary_document_url` 复核证据。
- 研究单个工厂的时间线可从[工厂里程碑](catalog/factory_milestones.csv)入手。仅凭一地关闭、另一地投产，无法确定两者之间有转移关系。

## 选择数据包

1. **按来源下载**。在[来源集合](catalog/collections.csv)查看各集合的观测年份和规模，再到[下载清单](catalog/downloads.csv)按 `collections` 查找压缩包。使用 `download_url` 下载，按 `bytes` 和 `sha256` 校验。历史补录可从[新增档案](catalog/historical_additions.csv)查起。
2. **做跨年比较**。均衡样本 ZIP 中的 [`balanced_observations.csv`](catalog/balanced_download.csv) 以实体与年份的组合为单位，共 733,565 行。[`balanced_events.csv`](catalog/balanced_event_download.csv) 以事件为单位，共 588,472 行。
3. **控制年度样本量**。观测表筛选 `equal_annual_sample = 1` 后每年 333 行，事件表筛选 `equal_annual_events = 1` 后每年 7 行。每年等量不代表每年跟踪同一批实体。其他加权方案见[分析口径](catalog/analysis_views.csv)和[权重字典](catalog/weight_dictionary.csv)。

均衡样本是合并数据的子集。[data](data/) 下的 CSV 也与部分发布包重叠。请按研究目的选择一份，避免重复计数。来源与原始材料见[来源目录](catalog/sources.csv)。

## 用 Python 核对清单

在仓库根目录运行以下代码即可汇总各包的观测和事件数量，无需下载全部 ZIP。

```python
import csv

with open("catalog/downloads.csv", encoding="utf-8-sig", newline="") as f:
    packages = list(csv.DictReader(f))
for field in ("observations", "events"):
    print(field, sum(int(row[field]) for row in packages))
```
