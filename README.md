<a href="https://github.com/yuye05/verification-gate-review/tree/main/examples/agent_rule_quality#九个固定案例">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="./assets/trace-mobile-still.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/trace-still.png">
    <source media="(max-width: 600px)" srcset="./assets/trace-mobile.svg">
    <source type="image/svg+xml" srcset="./assets/trace.svg">
    <img src="./assets/trace-still.png" width="100%" alt="测试通过 → 再次编辑 → 交付前重测。点击查看执行案例。">
  </picture>
</a>

I build small tools for learning and explore how to make agent workflows more reliable.

## 🧪 verification-gate-review

**测试刚刚通过，改了一行代码，还能直接交付吗？** 我写了一个 Python 工具，用独立标注的执行案例检查工作流规则。同一段「测试通过 → 再次编辑 → 尝试交付」的记录，交给两套规则，结果就不同。

| 交付规则 | 脚本演示里的结果 |
| --- | --- |
| 曾经测试通过即可交付 | **漏检** · 旧结果让改过的代码也获得放行 |
| 当前版本测试通过才可交付 | **拦截** · 代码已变，交付前需要重测 |

[查看规则体检演示 →](https://github.com/yuye05/verification-gate-review/tree/main/examples/agent_rule_quality) · [安装与运行](https://github.com/yuye05/verification-gate-review#快速开始)

## 📚 qt-vocab-system

C++17 和 Qt 6 写的英汉词汇学习工具。查一个词，做一轮英译中测验，答错的词会自动进入生词本，下次可以专门练习。

[查看学习与复习流程 →](https://github.com/yuye05/qt-vocab-system#学习与复习流程) · [编译说明](https://github.com/yuye05/qt-vocab-system#编译运行)

---

**我正在探索**　怎样从 Agent 的执行记录里，找到第一次偏离预期的动作？

交流与反馈 · [工作流验证 Issues](https://github.com/yuye05/verification-gate-review/issues) · [Qt 词汇工具 Issues](https://github.com/yuye05/qt-vocab-system/issues)
