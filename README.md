# Hardware testing, AI evaluation and data quality

My background is in electronic information engineering and biomedical engineering. I build test systems that trace a decision back to a measurement, a source document or a specific line in a log.

[**Engineering portfolio**](https://github.com/weizechen020420-sketch/engineering-portfolio)　·　[**耳机固件验收台**](https://weizechen020420-sketch.github.io/wearcheck/)　·　[**储能遥测对账**](https://weizechen020420-sketch.github.io/packetledger/grid-report.html)

### Would you ship this firmware?

[![Earbud test chart. Firmware B passes five more pairs, but two previously healthy pairs fail.](https://raw.githubusercontent.com/weizechen020420-sketch/engineering-portfolio/68c5b660f6b112b5f968dd1f43c8328d7ab4ffab/paired.svg)](https://weizechen020420-sketch.github.io/wearcheck/)

[WearCheck](https://github.com/weizechen020420-sketch/wearcheck) compares both ears of the same 24 devices. Select **E14** to trace the current and wake delay. Open **AI 报告核验** to see why a report that clears E04 fails review. Under **复测安排**, set a one-hour budget and require every new failure to get a bench slot.

### Other investigations

| Question | Interactive example | Source |
| --- | --- | --- |
| Can 20 cloud receipts still leave three measurements missing? | [Edge and cloud reconciliation](https://weizechen020420-sketch.github.io/packetledger/grid-report.html) | [Python · SQLite](https://github.com/weizechen020420-sketch/packetledger) |
| How much does a sensor forecast gain from seeing tomorrow’s reading? | [Simulated outages on a public CO₂ series](https://weizechen020420-sketch.github.io/gapbench/) | [Time series · Ridge regression](https://github.com/weizechen020420-sketch/gapbench) |
| Does a bilingual system still cite the right procedure after translation? | [Compare the original and translated queries](https://weizechen020420-sketch.github.io/scopebench/counterfactual.html) | [Information retrieval](https://github.com/weizechen020420-sketch/scopebench) |
| What happens when a product team checks an experiment 20 times? | [Change the stopping rule](https://weizechen020420-sketch.github.io/liftcheck/peeking.html) | [Experiment design](https://github.com/weizechen020420-sketch/liftcheck) |

For offline analysis, explore [CT reconstruction on a synthetic phantom](https://github.com/weizechen020420-sketch/device-evidence-lab#4-how-many-projections-does-the-reconstruction-need) and [review capacity for automated routing](https://github.com/weizechen020420-sketch/ai-release-eval#how-many-reviews-will-fit).

项目采用独立编写的案例、模拟设备日志和注明来源的公开观测数据。仓库保留样例、计算方法、失败案例和复现步骤。
