# 刘宸睿 | Chenrui Liu

厦门大学金融工程本科在读，预计 2027 年毕业。已获新加坡国立大学理学院量化金融硕士（MSc in Quantitative Finance）录取，预计 2027 年 8 月入学。

目前在北京，正在寻找量化研究方向的实习机会，主要关注商品期货与 CTA 策略、衍生品定价及多因子投资。

- **Research Interests** · Systematic Trading, Commodity Futures, Derivatives Pricing
- **Technical Skills** · Python, SQL, MATLAB, Pandas, NumPy, DuckDB, Git

## 实习经历

**中粮祈德丰商贸** ｜ 期现风控 ｜ 2026.10 – 至今

参与商品期货及场外衍生品的风险管理工作，涉及期权定价、Greeks 计算、对冲损益分析及风险敞口监控。

**国盛证券研究所** ｜ 宏观研究 ｜ 2026.05 – 2026.09

参与宏观经济研究与数据分析工作，关注宏观经济指标及其与金融市场之间的联系。

## 量化研究

### [A 股特质波动率因子研究与股指期货对冲](https://github.com/lcr041129/open_quant)

`Python` `DuckDB` `Factor Investing` `Event-driven Backtesting`

基于 [ShenzhenLime/open_quant](https://github.com/ShenzhenLime/open_quant) 开源框架，扩展因子评估与回测模块，研究 A 股低特质波动率异象（IVOL）在实际交易约束下的表现。

- **因子构建与检验**：基于滚动四因子回归估计特质波动率，进行市值中性化、分组检验及 MAX 因子正交化分析。
- **事件驱动回测**：引入整手交易、涨跌停、停牌、交易费用及持仓缓冲机制，分析资金规模与交易摩擦对组合表现的影响。
- **股指期货对冲**：基于中证 500 股指期货（IC）的历史合约数据，研究期现基差、合约换月及滚动 β 对冲效果。

2016–2026 年的历史样本中，市值中性化后的月均 Rank IC 约为 0.099。考虑交易约束后，250 万元模拟账户相对全市场等权基准的年化收益差为 1.44 个百分点，月度回归 Alpha 的 t 值为 1.42。

研究结果表明，截面选股能力与账户层面的超额收益之间仍存在明显差距。

[研究报告](https://github.com/lcr041129/open_quant/blob/research/spec-vol/docs/FACTOR_REPORT.md) · [回测引擎](https://github.com/lcr041129/open_quant/blob/research/spec-vol/research/backtest/engine.py) · [股指期货对冲](https://github.com/lcr041129/open_quant/tree/research/spec-vol/research/hedge) · [单元测试](https://github.com/lcr041129/open_quant/tree/research/spec-vol/tests)

## 学术研究

### Machine Learning for Corporate Credit Risk Prediction

*Working Paper*

基于 999 家 A 股上市中小企业的季度面板数据，研究机器学习方法在企业财务困境识别与 ST 风险预警中的应用。

- 构建涵盖财务状况、公司治理、创新能力、供应链及外部环境等维度的特征体系。
- 比较 Logistic Regression、XGBoost、LightGBM 和 CatBoost 等模型在非平衡样本下的预测表现。
- 采用扩展窗口（Expanding Window）开展跨期预测研究，并结合 SHAP 分析特征贡献。

### Production Strategy Optimization Based on Markov Decision Processes

*Proceedings of SPIE, Vol. 13965, 2025*

基于马尔可夫决策过程与贝尔曼方程，对多阶段生产决策问题进行建模与策略优化。

## Contact

[LinkedIn](https://www.linkedin.com/in/%E5%AE%B8%E7%9D%BF-%E5%88%98-092045447/)
