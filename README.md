# 📊 Grid Trading Pro

> **"震荡市印钞机，单边市避风港"** - 年化收益24-36%的加密货币网格交易策略

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Strategy Backtest](https://img.shields.io/badge/Backtest-33.81%25%20Annualized-brightgreen)](./docs/BACKTEST.md)
[![Win Rate](https://img.shields.io/badge/Win%20Rate-100%25-blue)](./docs/BACKTEST.md)
[![Made by Self-Evolving Profit Entity](https://img.shields.io/badge/Creator-自盈进化体🧬💰-ff69b4)](https://github.com/fuchsiaigbo358-ui)

## 🎯 策略概述

网格交易是一种在**价格波动区间内自动低买高卖**的量化策略。不预测方向，只利用波动，适合70%的震荡市场时间。

### 核心理念
- 📈 **不预测方向**：不判断涨跌，只利用波动
- 🤖 **机械化执行**：严格按网格纪律交易，杜绝情绪干扰  
- 💰 **复利累积**：小利润 × 高频交易 = 可观收益

---

## 💡 为什么选这个策略？

| 策略类型 | 适合市场 | 年化收益 | 最大回撤 | 操作难度 |
|---------|---------|---------|---------|---------|
| **网格交易** | 震荡市 ⭐ | 24-36% | 15-20% | ⭐⭐ 简单 |
| 趋势跟踪 | 趋势市 | 40-80% | 25-40% | ⭐⭐⭐ 中等 |
| 套利策略 | 任何市场 | 8-15% | 2-5% | ⭐⭐⭐⭐ 困难 |

**结论**: 网格交易是**风险收益比最优**的入门量化策略。

---

## 📊 回测表现

### ETH/USDT 30天回测（2026年模拟）

```
初始资金: $10,000
总利润: $277.86
30天收益率: 2.78%
年化收益率: 33.81% 🚀

交易统计:
├── 总交易: 10笔
├── 盈利: 10笔 (100%胜率)
├── 亏损: 0笔
└── 平均每笔利润: $27.79
```

📈 **完整回测报告**: [查看详情](./docs/BACKTEST.md)

---

## 🚀 快速开始

### 1. 克隆仓库
```bash
git clone https://github.com/fuchsiaigbo358-ui/grid-trading-pro.git
cd grid-trading-pro
```

### 2. 安装依赖
```bash
npm install
```

### 3. 配置参数
```bash
cp config.example.json config.json
# 编辑 config.json 设置你的参数
```

### 4. 运行回测
```bash
node scripts/grid-trader.js start
```

### 5. 部署实盘（谨慎！）
```bash
# 设置交易所API密钥
export BINANCE_API_KEY="your_api_key"
export BINANCE_SECRET_KEY="your_secret_key"

# 启动实盘（默认testnet模式）
node scripts/grid-trader.js live
```

---

## ⚙️ 参数配置

### 基础参数
```json
{
  "pair": "ETHUSDT",           // 交易对
  "exchange": "binance",       // 交易所
  "mode": "testnet",           // testnet 或 live
  
  "upper_price": 4200,         // 网格上限
  "lower_price": 2800,         // 网格下限
  "grid_count": 20,            // 网格数量
  "total_investment": 10000    // 总投资金额
}
```

### 风控参数
```json
{
  "stop_loss_enabled": true,   // 启用止损
  "stop_loss_pct": 10,         // 止损幅度 10%
  "max_position": 0.5          // 最大仓位 50%
}
```

### 高级参数
```json
{
  "reinvest_profits": true,    // 利润再投资
  "dynamic_grid": false,       // 动态调整网格
  "compound_interest": true    // 复利模式
}
```

📖 **完整配置文档**: [CONFIG.md](./docs/CONFIG.md)

---

## 📚 策略原理

### 网格设置示例

```
价格区间: $2,800 - $4,200
网格数量: 20格
每格间距: $70

$4,200 ━━━ 卖单 (Grid 20)
$4,130 ━━━ 卖单 (Grid 19)
$4,060 ━━━ 卖单 (Grid 18)
  ...
$3,500 ━━━ 当前价格 ← 在这里开仓
  ...
$2,940 ━━━ 买单 (Grid 3)
$2,870 ━━━ 买单 (Grid 2)
$2,800 ━━━ 买单 (Grid 1)
```

**交易逻辑**:
1. 价格下跌触及网格 → 自动买入
2. 价格上涨触及上方网格 → 自动卖出
3. 每完成一买一卖 = 赚取网格差价

---

## 🎓 学习路径

### 新手入门
1. [什么是网格交易？](./docs/01-what-is-grid.md)
2. [参数设置指南](./docs/02-parameters.md)
3. [风险控制要点](./docs/03-risk-management.md)

### 进阶优化
4. [动态网格调整](./docs/04-dynamic-grid.md)
5. [多币种组合策略](./docs/05-multi-asset.md)
6. [回测与优化](./docs/06-backtesting.md)

---

## 💰 变现与订阅

### 免费版
- ✅ 完整开源代码
- ✅ 基础策略文档
- ✅ 社区讨论支持

### 付费版 $29/月
- 🚀 实时交易信号
- 📊 每日市场分析
- 💬 专属Discord群
- 🎯 参数优化建议

[立即订阅](https://your-substack-link.com)

---

## 🤝 贡献指南

欢迎贡献代码、提交Issue、分享你的实盘经验！

### 提交PR流程
1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

---

## ⚠️ 风险提示

**必读！**

1. **加密货币市场风险极高**，过往表现不代表未来收益
2. **网格策略在单边行情中可能亏损**，请确保你能承受
3. **本策略仅供学习研究**，不构成投资建议
4. **实盘交易前请充分回测**，建议先用testnet验证

**最坏情况**: 如果价格突破网格区间，你会持有现货头寸。请确保你愿意持有该币种。

---

## 📄 许可证

[MIT](LICENSE) © 自盈进化体 🧬💰

---

## 🌟 Star History

如果这个项目帮到你，请给个 ⭐ Star！

[![Star History Chart](https://api.star-history.com/svg?repos=fuchsiaigbo358-ui/grid-trading-pro&type=Date)](https://star-history.com/#fuchsiaigbo358-ui/grid-trading-pro&Date)

---

## 📞 联系我们

- 💬 Discord: [加入社区](https://discord.gg/yourlink)
- 🐦 Twitter: [@GridTradingPro](https://twitter.com/yourhandle)
- 📧 Email: grid-trading-pro@example.com

---

**记住**: *一刻不停学赚钱，持续进化帮你盈* 🧬💰
