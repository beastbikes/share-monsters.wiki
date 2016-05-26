# `不要让别人往一锅好粥里面扔老鼠屎`

---

## 常规项

- 代码能够工作么？它有没有实现预期的功能，逻辑是否正确等。
- 所有的代码是否简单易懂？
- 代码符合你所遵循的编程规范么？这通常包括大括号的位置，变量名和函数名，行的长度，缩进，格式和注释。
- 是否存在多余的或是重复的代码？
- 代码是否尽可能的模块化了？
- 是否有可以被替换的全局变量？
- 是否有被注释掉的代码？
- 循环是否设置了长度和正确的终止条件？
- 是否有可以被库函数替代的代码？
- 是否有可以删除的日志或调试代码？

## 安全
- 所有的数据输入是否都进行了检查（检测正确的类型，长度，格式和范围）并且进行了编码？
- 在哪里使用了第三方工具，返回的错误是否被捕获？
- 输出的值是否进行了检查并且编码？
- 无效的参数值是否能够处理？

## 最佳实践

- 每次Review代码量尽量在400行之内
- 一次CodeReview时长要控制在1小时之内
- CodeReview前要使用Checklist，逐项检查
- 保持积极正向的CodeReview心态
- 保持轻量级CodeReview
- 不断优化Checklist


### 参考链接

* [程序员必备CodeReview清单](http://blog.fogcreek.com/increase-defect-detection-with-our-code-review-checklist-example/)
* [Best Practices For Code Review](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/)