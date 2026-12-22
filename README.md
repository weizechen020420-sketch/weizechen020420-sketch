# Software testing for connected devices

I study biomedical engineering and have a background in electronic information engineering. I'm interested in the gap between what a sensor records and what eventually reaches an application.

## [Motion Relay](https://github.com/weizechen020420-sketch/motion-relay#readme)

In a [wrist activity benchmark](https://github.com/weizechen020420-sketch/motion-relay/blob/main/MODEL.md), one participant contributed 245 recordings and another contributed six. The same classifier scored **70.78%** when every recording counted equally and **65.09%** when every person counted equally.

I also tested what happens after classification. In a simulated outage, sending uncertain cases first got 36 more review requests to the server on time. The cost was 11 fewer correct automatic labels within the five-second deadline. For a live activity display, I'd keep the original queue order.

[Compare the queues](https://weizechen020420-sketch.github.io/motion-relay/#delivery) · [Inspect the Python and SQLite retry test](https://github.com/weizechen020420-sketch/motion-relay/blob/main/test_receiver.py)

## Other work

- [PacketLedger](https://weizechen020420-sketch.github.io/packetledger/grid-report.html) reconciles device samples with server receipts. In the example, both sides have 20 rows and three samples are still missing.
- [ScopeBench](https://weizechen020420-sketch.github.io/scopebench/review.html#H23) caught a search regression that only appeared in English. The Chinese query correctly returned no result.

[Project index](https://github.com/weizechen020420-sketch/engineering-portfolio#readme) · [中文导读](https://github.com/weizechen020420-sketch/engineering-portfolio/blob/main/PATH.md#中文导读)
