# 🤝 贡献指南

感谢你对 Grid Trading Pro 的兴趣！我们欢迎各种形式的贡献。

## 🎯 如何贡献

### 报告 Bug
如果你发现了bug，请提交 Issue，并包含：
- 问题描述
- 复现步骤
- 期望行为
- 实际行为
- 环境信息（Node版本、操作系统等）

### 提交新功能
1. 先 Fork 本仓库
2. 创建你的特性分支：`git checkout -b feature/AmazingFeature`
3. 提交更改：`git commit -m 'Add some AmazingFeature'`
4. 推送分支：`git push origin feature/AmazingFeature`
5. 创建 Pull Request

### 改进文档
文档也是代码！发现错别字、表述不清或缺失的内容，欢迎直接PR。

### 分享实盘经验
如果你用这套策略实盘交易了，欢迎分享：
- 你的参数配置
- 交易结果（盈亏）
- 遇到的问题和改进建议

## 📋 提交规范

### Commit Message 格式
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type**:
- `feat`: 新功能
- `fix`: 修复bug
- `docs`: 文档更新
- `style`: 代码格式（不影响功能）
- `refactor`: 代码重构
- `test`: 测试相关
- `chore`: 构建过程或辅助工具的变动

**Example**:
```
feat(strategy): add dynamic grid adjustment

- Calculate ATR to adjust grid spacing
- Update grid when volatility changes > 20%
- Add config option for dynamic mode

Closes #123
```

### 代码规范
- 使用 ESLint 进行代码检查
- 函数必须有 JSDoc 注释
- 变量命名清晰，避免单字母变量
- 复杂逻辑需要注释说明

## 🧪 测试

提交 PR 前请确保：
- [ ] 代码能正常运行
- [ ] 没有引入新的 bug
- [ ] 更新了相关文档
- [ ] 添加了必要的测试用例

运行测试：
```bash
npm test
```

## 💬 交流渠道

- 💬 Discord: [加入社区](https://discord.gg/yourlink)
- 🐦 Twitter: [@GridTradingPro](https://twitter.com/yourhandle)
- 📧 Email: grid-trading-pro@example.com

## 🎁 贡献者福利

- 🌟 你的 GitHub 头像会出现在 README 的贡献者列表
- 📝 重要贡献者会获得付费版终身免费使用权
- 🎉 每季度评选最佳贡献者，赠送加密货币奖励

---

再次感谢你的贡献！让我们一起把这个策略做得更好 🧬💰
