## Ethan Wu · 吴奕辰

I build FPGA systems for low-latency market data and study how wearable sensors can anticipate changes in gait. I publish as **Yichen Wu**.

I graduated *cum laude* from The Storm King School in 2026 and will start electrical engineering at NYU Tandon in January 2027.

[Portfolio](https://ethan527w.github.io/) · [中文](https://ethan527w.github.io/zh-index.html) · [Academic CV](https://ethan527w.github.io/assets/Ethan_Wu_Academic_CV.pdf) · [Writing](https://ethan527w.github.io/writing.html)

**[TickFlow](https://github.com/ethan527w/TickFlow-v2) · When should an order book stop quoting?**  
I built a Nasdaq ITCH pipeline in SystemVerilog. When I skipped sequence 8 in an FPGA replay, the book stopped after five quotes. After a reset, [all 4,096 samples matched](https://github.com/ethan527w/TickFlow-v2/blob/master/docs/closeout.md) the first run.

**[TAXI · PR #50](https://github.com/fpganinja/taxi/pull/50) · What did nine passing tests miss?**  
I made a 10G Ethernet MAC flag good packets as bad. All nine tests still passed. My cocotb check caught the injected fault in both receive tests.

**[Gait forecasting](https://github.com/ethan527w/FOG_Algorithm_Comparison_LOSOCV) · Can four seconds of motion predict the next two?**  
I compared eight models for forecasting freezing of gait in Parkinson’s disease. Across 16 held-out participants, two CNNs tied on mean F1, but the smaller one had higher recall. [Paper](https://doi.org/10.1115/DMD2026-1095) · [Results](https://github.com/ethan527w/FOG_Algorithm_Comparison_LOSOCV/blob/main/report_LOSOCV)
