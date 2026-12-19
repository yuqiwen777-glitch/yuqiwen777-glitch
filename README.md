# Yujie

Software engineering student · Synthetic data & AI evaluation · 中英双语写作者

## [FactPair](https://github.com/yuqiwen777-glitch/factpair)　用可执行的合成任务检验双语数字核查

用 Python 构造 500 组对照账表、1,000 条工具调用任务，并回放检查证据、写入和最终状态。在 200 条合成测试样本中，全文匹配漏掉 25 个金额互换案例，逐行匹配又误报了 50 份正确稿件。

[逐步回放](https://yuqiwen777-glitch.github.io/factpair/lab.html) · [生成与验证](https://github.com/yuqiwen777-glitch/factpair/blob/main/synthesis.py) · [复现实验](https://github.com/yuqiwen777-glitch/factpair#reproduce) · [在线审校](https://yuqiwen777-glitch.github.io/factpair/)

## [TutorJury](https://github.com/yuqiwen777-glitch/tutorjury)　能识别学生的错误，就能给出下一步吗？

复算 MRBench 开发集中的 300 段数学对话。GPT4 的错误识别完全达标率为 94%，可操作性为 46%。这些数字来自历史回答的公开标注。也可以导入自己的模型输出，邀请同事独立盲评，对分歧题保存裁决及依据。

[打开评测台](https://yuqiwen777-glitch.github.io/tutorjury/?v=3) · [复算结果](https://github.com/yuqiwen777-glitch/tutorjury/blob/main/results.json) · [浏览器测试](https://github.com/yuqiwen777-glitch/tutorjury/blob/main/browser.test.cjs)

## [PageBurst](https://github.com/yuqiwen777-glitch/pageburst)　50 本绘本同时生成，先给谁看第一页？

默认模拟中，预览优先将首张等待 P95 从 352 秒降到 48 秒，整本完成时间的中位数却增加了 35 秒。可导入自己的服务耗时，重放任务、比较策略并扫描并发容量。

[运行模拟](https://yuqiwen777-glitch.github.io/pageburst/) · [调度器](https://github.com/yuqiwen777-glitch/pageburst/blob/main/core.js) · [复现实验](https://github.com/yuqiwen777-glitch/pageburst/blob/main/benchmark.js)

## More projects

| Project | Try it |
| --- | --- |
| [CodeLab](https://github.com/yuqiwen777-glitch/codingapp) · React + TypeScript | [在浏览器运行 Python 与 SQLite 练习](https://yuqiwen777-glitch.github.io/codingapp/) |
| [Healthy Life](https://github.com/yuqiwen777-glitch/healthy-life) · React + TypeScript | [按日记录习惯，比较相邻周期](https://yuqiwen777-glitch.github.io/healthy-life/) |

Built with AI coding assistance. Reproduction steps and limitations are in each repository.

