- [Gemini CLI documentation | Gemini CLI](https://geminicli.com/docs/);
- [Gemini CLI 安装和使用教程（新手入门指南](https://zhuanlan.zhihu.com/p/1922310472163632592);

```bash
//如果你想长期使用 Gemini-CLI，推荐使用全局安装：
npm install -g @google/gemini-cli
```

确认是否安装成功

```bash
gemini --version
```

或：

```bash
which gemini
```

```bash
gemini --help
```

登录 / 初始化

```bash
gemini auth login
```

```
/settings
```

```
gemini --model gemini-3
gemini --model gemini-3-pro
```

为什么 Gemini-3 被放在 Preview？

不是因为“不成熟”，而是因为：

- API / CLI 行为可能会变
- Prompt 兼容性可能会调整
- 成本 / 限额策略可能更新



