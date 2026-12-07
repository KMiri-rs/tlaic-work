# zjp-CN 在 KeeCo 的贡献统计

统计快照：2026-12-06；仓库：[`TongmingLAIC/KeeCo`](https://github.com/TongmingLAIC/KeeCo)。Git 贡献身份合并 `zhoujiping@tlaic.ac.cn` 与 `jiping_zhou@foxmail.com`；GitHub 贡献按账号 `zjp-CN` 统计。

## 数量概览

| 维度 | 数量 | 统计口径 |
| --- | ---: | --- |
| Git commit | **677** | 仓库本地全部可见历史中两个邮箱的提交合并 |
| commit 新增行 | **37,592** | Git `numstat`，按两个邮箱的提交累计 |
| commit 删除行 | **9,579** | 同上 |
| 创建 issue | **71** | `gh issue list --author zjp-CN --state all` |
| 创建 PR | **99** | `gh pr list --state all` 中作者为 zjp-CN |
| 创建 PR 状态 | 97 合并、2 关闭 | 99 个自己创建的 PR |
| 合并他人 PR | **198** | 遍历 KeeCo 全部 PR，`mergedBy.login == zjp-CN` 且作者不是 zjp-CN |
| 关闭他人但未合并 PR | **3** | 对全部非合并关闭 PR 逐一读取 issue `closed_by`，过滤关闭者 zjp-CN 且作者不是 zjp-CN |
| 审查/处置他人 PR（去重） | **201** | 上述合并与仅关闭的 PR；两类互斥 |

## 开发维度

按自己创建的 PR 标题前缀归类：chore 5、docs 4、feat 9、fix 65、sync 2、其他/同步 14。主题集中在 KeeCo 的功能与缺陷修复、管理控制台和 Office 编辑体验、会话/工作区交互、项目文档与开发维护。

提交新增/删除行数与 PR diff 统计口径不同：前者是按提交逐个累计的 Git numstat；后者是 PR 整体变更，可能包含同一文件后续修改或合并内容，因此不混用。

## PR diff 参考

自己创建的 99 个 PR 整体 diff 为 **+66,703 / -10,915 行**。该值仅作为 PR 变更规模参考，正式代码行贡献按上表提交统计。

详见 [PR 统计与明细](pr.md)。
