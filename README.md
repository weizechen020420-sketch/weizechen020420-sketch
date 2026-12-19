# Software reliability, AI evaluation and data

I’m interested in remote teams that build software for people in different markets. My background is in electronic information engineering and biomedical engineering. I use Python, SQL and JavaScript to investigate where a system fails and give the next engineer a way to reproduce it.

[**All projects**](https://github.com/weizechen020420-sketch/engineering-portfolio) · [**Recover a failed import**](https://weizechen020420-sketch.github.io/syncclinic/#restart-3) · [**Review an AI incident**](https://weizechen020420-sketch.github.io/service-atlas/) · [**Test a translation**](https://weizechen020420-sketch.github.io/localeproof/)

### A global dashboard says 99%. What did customers in Asia experience?

[![A synthetic incident in Service Atlas. The global on-time target passes while Asia Pacific falls to 93.057%. Neither fallback meets both regional targets.](https://raw.githubusercontent.com/weizechen020420-sketch/engineering-portfolio/main/regions.svg)](https://weizechen020420-sketch.github.io/service-atlas/)

In this simulated incident, 408 of 5,876 Asia-Pacific requests missed the deadline. A backup model reduced misses to 35, but too many timely replies were invalid. [Switch regions and routing policies](https://weizechen020420-sketch.github.io/service-atlas/) or [check the calculation](https://github.com/weizechen020420-sketch/service-atlas/blob/main/atlas.py).

### Explore the work

| Area | Try it | See how it works |
| --- | --- | --- |
| API integration | [Interrupt page two of a ticket import](https://weizechen020420-sketch.github.io/syncclinic/#restart-3) | [HTTP and SQLite recovery](https://github.com/weizechen020420-sketch/syncclinic) · [Index trade-offs](https://github.com/weizechen020420-sketch/syncclinic/blob/main/INDEXING.md) |
| Internationalization | [Find a missing variable](https://weizechen020420-sketch.github.io/localeproof/) · [Test German and Arabic layouts](https://weizechen020420-sketch.github.io/localeproof/preview.html) | [Shared browser and Node.js rules](https://github.com/weizechen020420-sketch/localeproof) |
| AI evaluation | [Inspect a misleading invoice citation](https://weizechen020420-sketch.github.io/scopebench/review.html#H23) | [Change review](https://github.com/weizechen020420-sketch/scopebench/pull/1) · [Support handoff](https://github.com/weizechen020420-sketch/scopebench/blob/main/SUPPORT.md) |
| Product analytics | [Compare three support experiments](https://weizechen020420-sketch.github.io/liftcheck/mix.html) | [SQL](https://github.com/weizechen020420-sketch/liftcheck/blob/main/mix.sql) · [Decision brief](https://github.com/weizechen020420-sketch/liftcheck/blob/main/BRIEF.md) |
| Engineering data | [Forecast a sensor outage](https://weizechen020420-sketch.github.io/gapbench/) · [Compare firmware versions](https://weizechen020420-sketch.github.io/wearcheck/) | [Public data and methods](https://github.com/weizechen020420-sketch/gapbench/blob/main/DATA.md) · [Device acceptance criteria](https://github.com/weizechen020420-sketch/wearcheck/blob/main/PRODUCT.md) |

These AI-assisted personal projects use synthetic examples or cited public data. The repos include runnable tests, reported failures and instructions to reproduce the results.

中文入口　[接口中断恢复](https://weizechen020420-sketch.github.io/syncclinic/#cycle-2) · [亚太服务故障](https://weizechen020420-sketch.github.io/service-atlas/) · [多语言排版检查](https://weizechen020420-sketch.github.io/localeproof/preview.html#guide) · [作品总览](https://github.com/weizechen020420-sketch/engineering-portfolio)
