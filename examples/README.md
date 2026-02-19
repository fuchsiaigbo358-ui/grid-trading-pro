# 快速开始示例

## 示例1: 基础回测

```javascript
const GridTrader = require('../scripts/grid-trader');

// 创建交易者实例
const trader = new GridTrader('./config.json');

// 计算网格
trader.calculateGrids();

// 运行30天模拟
trader.simulateTrading(30);
```

运行:
```bash
node examples/basic-backtest.js
```

---

## 示例2: 自定义参数

```javascript
const GridTrader = require('../scripts/grid-trader');

// 创建自定义配置
const customConfig = {
  pair: "BTCUSDT",
  upper_price: 75000,
  lower_price: 55000,
  grid_count: 25,
  total_investment: 50000
};

// 保存配置
fs.writeFileSync('./custom-config.json', JSON.stringify(customConfig, null, 2));

// 运行回测
const trader = new GridTrader('./custom-config.json');
trader.calculateGrids();
trader.simulateTrading(90); // 90天回测
```

---

## 示例3: 多币种对比

```javascript
const assets = [
  { pair: 'BTCUSDT', upper: 75000, lower: 55000, investment: 20000 },
  { pair: 'ETHUSDT', upper: 4500, lower: 2800, investment: 15000 },
  { pair: 'SOLUSDT', upper: 180, lower: 100, investment: 10000 }
];

for (const asset of assets) {
  console.log(`\n🔄 Testing ${asset.pair}...`);
  
  const config = {
    pair: asset.pair,
    upper_price: asset.upper,
    lower_price: asset.lower,
    grid_count: 20,
    total_investment: asset.investment
  };
  
  fs.writeFileSync('./temp-config.json', JSON.stringify(config));
  const trader = new GridTrader('./temp-config.json');
  trader.calculateGrids();
  trader.simulateTrading(30);
}
```

---

## 示例4: 参数优化搜索

```javascript
// 寻找最优网格数量
const bestResults = [];

for (let grids = 10; grids <= 50; grids += 5) {
  const config = {
    pair: "ETHUSDT",
    upper_price: 4200,
    lower_price: 2800,
    grid_count: grids,
    total_investment: 10000
  };
  
  fs.writeFileSync('./optimize-config.json', JSON.stringify(config));
  const trader = new GridTrader('./optimize-config.json');
  trader.calculateGrids();
  
  // 这里简化处理，实际应该运行完整回测
  console.log(`Testing ${grids} grids...`);
}
```

---

## 运行所有示例

```bash
# 基础回测
node examples/basic-backtest.js

# 自定义参数
node examples/custom-params.js

# 多币种对比
node examples/multi-asset.js

# 参数优化
node examples/optimize.js
```

---

## 💡 提示

1. **先跑回测**: 实盘前至少跑3个月的历史回测
2. **小资金测试**: 先用 $100-500 在 testnet 验证
3. **记录日志**: 每次交易都记录，方便复盘优化
4. **不要All-in**: 单个策略最多投入50%资金

有问题？查看 [完整文档](../README.md) 或加入我们的 Discord！
