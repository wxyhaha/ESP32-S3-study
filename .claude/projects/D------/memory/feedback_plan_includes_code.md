---
name: plan-includes-full-code
description: 每日学习计划中必须包含当天完整的可运行代码
metadata:
  type: feedback
---

每日学习计划文档（`_daily/day{N}-{topic}-计划.md`）中必须包含当天完整的可运行代码，而非仅步骤说明。

**Why:** 用户需要一份可独立参考的文档，能直接复制代码上传运行，不用切换文件。分步写的代码分散在会话中，不方便日后复用。

**How to apply:** 生成计划时，在文档末尾附上完整代码块，标注文件命名建议（如"以上代码保存为 `main.py`"）。代码需经过验证可运行，包含完整的 import → 初始化 → 主循环结构。
