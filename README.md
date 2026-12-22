# From sensor signals to reliable AI services

I'm a biomedical engineering graduate student with a background in electronic information engineering. This portfolio explores connected-device software, focusing on what happens when a sensor, a model or a network fails.

**Project scope:** Independent, AI-assisted projects using public data and simulated failures. Real-device, clinical and production use require separate validation.

**[Start with the interactive tour](https://weizechen020420-sketch.github.io/motion-relay/tour.html)** · [All 12 projects](https://github.com/weizechen020420-sketch/engineering-portfolio#readme) · [中文路线](https://github.com/weizechen020420-sketch/engineering-portfolio/blob/main/PATH.md#中文导读)

## One prediction, five engineering questions

A wrist tracker classifies a movement as walking. What has to go right before a user can trust the result?

| Stage | Question | Project |
| :--- | :--- | :--- |
| 01 · Measurement | Did the sensor freeze, or did the wearer stop moving? | [Device Evidence Lab](https://github.com/weizechen020420-sketch/device-evidence-lab#readme) |
| 02 · Edge AI | Does the classifier work on a new wearer? | [Motion Relay](https://github.com/weizechen020420-sketch/motion-relay#readme) |
| 03 · Delivery | Did a retry create a duplicate or fill a gap? | [PacketLedger](https://github.com/weizechen020420-sketch/packetledger#readme) |
| 04 · Services | Can a global average hide a regional outage? | [Service Atlas](https://github.com/weizechen020420-sketch/service-atlas#readme) |
| 05 · AI evaluation | Does the cited evidence support the answer in both languages? | [ScopeBench](https://github.com/weizechen020420-sketch/scopebench#readme) |

## A decision from Motion Relay

In a simulated outage, prioritizing human review delivered **36 more review requests** on time, but **11 fewer correct automatic labels** met the same deadline. [Switch the queue policy](https://weizechen020420-sketch.github.io/motion-relay/#delivery) to see which predictions were delayed.

[Reproduce the experiment](https://github.com/weizechen020420-sketch/motion-relay/blob/main/PIPELINE.md) · [Read the engineering notes](https://github.com/weizechen020420-sketch/engineering-portfolio/blob/main/PATH.md) · [Check the test runs](https://github.com/weizechen020420-sketch/motion-relay/actions)


