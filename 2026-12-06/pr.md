# KeeCo PR 贡献与审查清单

更新时间：2026-12-06。PR 元数据由 `gh pr list --repo TongmingLAIC/KeeCo --state all --limit 10000` 获取；关闭者通过 `gh api repos/TongmingLAIC/KeeCo/issues/{number}` 读取。

## 自己创建的 PR（99）

| PR | 标题 | 状态 | +行 | -行 |
| ---: | --- | --- | ---: | ---: |
| [#3](https://github.com/TongmingLAIC/KeeCo/pull/3) | fix: 修复 Windows 会话发送失败（目录 fsync / 代码档案路径序 / 幂等上传残留） | MERGED | 692 | 365 |
| [#5](https://github.com/TongmingLAIC/KeeCo/pull/5) | fix(dev): profile 检查先于统一存储门禁，修复 setup 契约测试 | MERGED | 6 | 2 |
| [#13](https://github.com/TongmingLAIC/KeeCo/pull/13) | fix(app): 归一化账户菜单条目样式，修复帮助按钮不对齐 | MERGED | 26 | 3 |
| [#14](https://github.com/TongmingLAIC/KeeCo/pull/14) | fix(styling): 智能体中心工具栏改用共享 ListToolbar，间距对齐设计令牌 | MERGED | 26 | 27 |
| [#15](https://github.com/TongmingLAIC/KeeCo/pull/15) | fix(admin): 新增供应商抽屉补齐设计稿文案并统一表单间距 | MERGED | 40 | 7 |
| [#16](https://github.com/TongmingLAIC/KeeCo/pull/16) | chore(claude): 新增 figma-cache skill，经济访问 Figma 设计稿并本地缓存 | MERGED | 84 | 0 |
| [#18](https://github.com/TongmingLAIC/KeeCo/pull/18) | fix(client): 主页会话框模型按钮去重图标，仅保留模型来源标记 | MERGED | 14 | 12 |
| [#19](https://github.com/TongmingLAIC/KeeCo/pull/19) | fix(admin): 新建工作流对齐设计稿抽屉并统一弹层滚动条与表单提示风格 | MERGED | 229 | 54 |
| [#20](https://github.com/TongmingLAIC/KeeCo/pull/20) | fix(admin): 会话监控列表对齐设计稿并解除刷新按钮联动 | MERGED | 132 | 67 |
| [#21](https://github.com/TongmingLAIC/KeeCo/pull/21) | fix(admin): 模型列表头部对齐设计稿两行工具栏布局 | MERGED | 171 | 136 |
| [#24](https://github.com/TongmingLAIC/KeeCo/pull/24) | fix(admin): 标签列表头部对齐设计稿三行工具栏布局 | MERGED | 556 | 90 |
| [#26](https://github.com/TongmingLAIC/KeeCo/pull/26) | fix(admin): 智能体编辑对话外观对齐设计稿左右分栏与预览 | MERGED | 835 | 279 |
| [#28](https://github.com/TongmingLAIC/KeeCo/pull/28) | fix(workspace): 能力悬浮菜单对齐控制台子菜单的流畅度 | MERGED | 9 | 2 |
| [#30](https://github.com/TongmingLAIC/KeeCo/pull/30) | fix(session): 切回标签页时远端会话列表不再闪现加载提示 | MERGED | 102 | 2 |
| [#35](https://github.com/TongmingLAIC/KeeCo/pull/35) | fix(session): 切回标签页时侧栏列表不再闪现加载与占位抖动 | MERGED | 236 | 4 |
| [#37](https://github.com/TongmingLAIC/KeeCo/pull/37) | fix(session): 日程来源添加入口卡片化并对齐设计稿样式 | MERGED | 37 | 14 |
| [#40](https://github.com/TongmingLAIC/KeeCo/pull/40) | fix(automation): automations 页面左右布局、图标抖动修复与模板列表/空状态样式调整 | MERGED | 69 | 11 |
| [#42](https://github.com/TongmingLAIC/KeeCo/pull/42) | fix(console): 周期按钮 hover 不再抖动 | MERGED | 4 | 1 |
| [#44](https://github.com/TongmingLAIC/KeeCo/pull/44) | fix(console): 实例与运行时服务监控页左右布局 + 快速上滑全页滚动条闪现 | MERGED | 269 | 297 |
| [#45](https://github.com/TongmingLAIC/KeeCo/pull/45) | fix(admin): 平台用量指标卡片整卡做成单一按钮 | MERGED | 20 | 39 |
| [#50](https://github.com/TongmingLAIC/KeeCo/pull/50) | fix(plugin-platform): 遗留租户键控插件状态由可信宿主认领后再升级 v3 | MERGED | 139 | 57 |
| [#52](https://github.com/TongmingLAIC/KeeCo/pull/52) | fix(editor-tab): 标签页文件名按钮悬浮不再变色 | MERGED | 7 | 0 |
| [#54](https://github.com/TongmingLAIC/KeeCo/pull/54) | fix(console-tabs): 管理页标签统一为编辑器卡片式并支持溢出滚动 | MERGED | 136 | 72 |
| [#68](https://github.com/TongmingLAIC/KeeCo/pull/68) | fix: 本机企业邀请诚实 503、管理标签页刷新保活与部署架构文档 | MERGED | 273 | 7 |
| [#77](https://github.com/TongmingLAIC/KeeCo/pull/77) | fix(admin): console/users 列表与成员详情样式微调 | MERGED | 46 | 11 |
| [#80](https://github.com/TongmingLAIC/KeeCo/pull/80) | fix(ui): 放映模式背景透明导致未占满视口 | MERGED | 6 | 3 |
| [#81](https://github.com/TongmingLAIC/KeeCo/pull/81) | fix(ui): 放映模式快捷键在焦点离层后失效 | MERGED | 48 | 44 |
| [#82](https://github.com/TongmingLAIC/KeeCo/pull/82) | feat(office): 幻灯片缩略图 Ctrl+C / Ctrl+V 复制粘贴整页 | MERGED | 57 | 5 |
| [#83](https://github.com/TongmingLAIC/KeeCo/pull/83) | feat(office): 幻灯片缩略图支持 Delete 键删除选中页 | MERGED | 43 | 4 |
| [#84](https://github.com/TongmingLAIC/KeeCo/pull/84) | fix(office): Ctrl+Z 撤销快捷键失效与栈空假撤销 | MERGED | 47 | 21 |
| [#85](https://github.com/TongmingLAIC/KeeCo/pull/85) | fix(office): PPT 切换/删除幻灯片不再重绘整个窗口 | MERGED | 135 | 15 |
| [#89](https://github.com/TongmingLAIC/KeeCo/pull/89) | fix(office): 打开 PPT 后裸方向键直接翻页 | MERGED | 74 | 0 |
| [#92](https://github.com/TongmingLAIC/KeeCo/pull/92) | feat(office): PPT 字体菜单支持选择字体与增大/减小字号 | MERGED | 196 | 28 |
| [#94](https://github.com/TongmingLAIC/KeeCo/pull/94) | fix(office): stop PPT selection chrome from moving the canvas | MERGED | 173 | 140 |
| [#101](https://github.com/TongmingLAIC/KeeCo/pull/101) | fix: files 页 sess-tabs 独占主区并合并文档状态栏（#93） | MERGED | 501 | 276 |
| [#109](https://github.com/TongmingLAIC/KeeCo/pull/109) | Handle oversized Office document state writes | MERGED | 149 | 17 |
| [#110](https://github.com/TongmingLAIC/KeeCo/pull/110) | Prevent PowerPoint text box drift after drag release | MERGED | 513 | 52 |
| [#113](https://github.com/TongmingLAIC/KeeCo/pull/113) | 修复文件列表悬浮高亮，调大行高，默认主题改为深蓝 | MERGED | 34 | 20 |
| [#114](https://github.com/TongmingLAIC/KeeCo/pull/114) | Hide ASR and security entries from the console menu | MERGED | 3 | 2 |
| [#118](https://github.com/TongmingLAIC/KeeCo/pull/118) | 控制台模型列表：单击行改为右侧抽屉展示详情，不再新开标签页 | MERGED | 64 | 18 |
| [#123](https://github.com/TongmingLAIC/KeeCo/pull/123) | 控制台模型详情：美化页头与基本信息分区 | MERGED | 54 | 68 |
| [#124](https://github.com/TongmingLAIC/KeeCo/pull/124) | 控制台模型详情：重做协议路由面板 | MERGED | 444 | 232 |
| [#125](https://github.com/TongmingLAIC/KeeCo/pull/125) | 控制台模型详情：价格面板改描述列表，修复弹框滚动条与按钮误开抽屉 | MERGED | 77 | 269 |
| [#126](https://github.com/TongmingLAIC/KeeCo/pull/126) | Pin the console home tab so it always stays open | MERGED | 68 | 48 |
| [#132](https://github.com/TongmingLAIC/KeeCo/pull/132) | PPT: implement strikethrough in font menu | MERGED | 125 | 7 |
| [#133](https://github.com/TongmingLAIC/KeeCo/pull/133) | PPT: implement superscript and subscript | MERGED | 620 | 28 |
| [#138](https://github.com/TongmingLAIC/KeeCo/pull/138) | feat(office): unify PPT text rendering and in-place editing | MERGED | 2919 | 703 |
| [#140](https://github.com/TongmingLAIC/KeeCo/pull/140) | fix(office): 将 PPT 页面操作移到底部栏并优化布局 | MERGED | 259 | 166 |
| [#143](https://github.com/TongmingLAIC/KeeCo/pull/143) | fix(office): keep PPT underlines continuous with uniform thickness and spacing | MERGED | 520 | 73 |
| [#144](https://github.com/TongmingLAIC/KeeCo/pull/144) | fix(office): allow underline and other styles on selected PPT text | MERGED | 158 | 1 |
| [#146](https://github.com/TongmingLAIC/KeeCo/pull/146) | fix(office): preserve PPT text styles across paragraph breaks | MERGED | 555 | 34 |
| [#147](https://github.com/TongmingLAIC/KeeCo/pull/147) | feat(office): add PPT character spacing with a compact preset popover | MERGED | 737 | 16 |
| [#148](https://github.com/TongmingLAIC/KeeCo/pull/148) | feat(office): add PPT text highlighting for objects and selections | MERGED | 1274 | 24 |
| [#181](https://github.com/TongmingLAIC/KeeCo/pull/181) | fix(office): report a mixed font for a text box with differing run fonts | MERGED | 95 | 8 |
| [#182](https://github.com/TongmingLAIC/KeeCo/pull/182) | feat(office): set PPT paragraph line spacing from the toolbar | MERGED | 518 | 32 |
| [#208](https://github.com/TongmingLAIC/KeeCo/pull/208) | fix(plugin-platform): drop retired standard-state fence triggers on legacy databases | MERGED | 20 | 2 |
| [#210](https://github.com/TongmingLAIC/KeeCo/pull/210) | fix(deps): refresh stale package-lock workspace graph after builtin→modules move | MERGED | 32 | 32 |
| [#220](https://github.com/TongmingLAIC/KeeCo/pull/220) | fix(plugins): export evidence receipt helpers from the sessions portable bundle | MERGED | 13 | 8 |
| [#251](https://github.com/TongmingLAIC/KeeCo/pull/251) | chore: normalize workspace entry ordering in package-lock.json | MERGED | 35 | 35 |
| [#257](https://github.com/TongmingLAIC/KeeCo/pull/257) | fix(office): single merge menu button with a clearer merged-cells icon | MERGED | 37 | 53 |
| [#288](https://github.com/TongmingLAIC/KeeCo/pull/288) | fix(office): clear formula cells and avoid redundant viewport reads | MERGED | 156 | 17 |
| [#310](https://github.com/TongmingLAIC/KeeCo/pull/310) | fix(office): display and manage sheet charts and unblock cell saves | MERGED | 1755 | 309 |
| [#352](https://github.com/TongmingLAIC/KeeCo/pull/352) | fix(office): consolidate sheet statusbar controls and improve range navigation | MERGED | 674 | 270 |
| [#355](https://github.com/TongmingLAIC/KeeCo/pull/355) | fix(office): allow worksheet filters in chart workbooks | MERGED | 64 | 1 |
| [#357](https://github.com/TongmingLAIC/KeeCo/pull/357) | fix(office): 修复含图表工作簿隐藏列被拒绝的问题 | MERGED | 55 | 0 |
| [#453](https://github.com/TongmingLAIC/KeeCo/pull/453) | fix(office): repair table styling and simplify table interactions | MERGED | 1345 | 128 |
| [#459](https://github.com/TongmingLAIC/KeeCo/pull/459) | fix(office): preserve sheet contents and refine find and replace | MERGED | 221 | 130 |
| [#464](https://github.com/TongmingLAIC/KeeCo/pull/464) | fix(office): correct sheet sizing and text visibility | MERGED | 371 | 81 |
| [#518](https://github.com/TongmingLAIC/KeeCo/pull/518) | fix(files): 默认收起资料文件导航栏 | MERGED | 12 | 3 |
| [#530](https://github.com/TongmingLAIC/KeeCo/pull/530) | fix(office): restore toolbar arrow visibility and align Word color panels | MERGED | 265 | 11 |
| [#532](https://github.com/TongmingLAIC/KeeCo/pull/532) | fix(session): 默认收起文档侧栏的文件导航 | MERGED | 2 | 2 |
| [#545](https://github.com/TongmingLAIC/KeeCo/pull/545) | fix(session): 修复协作文档宽度、PPT 工具栏滚动及引用反馈 | MERGED | 336 | 33 |
| [#546](https://github.com/TongmingLAIC/KeeCo/pull/546) | feat(session): PPT 工具栏默认收起并记住用户设置 | MERGED | 120 | 8 |
| [#549](https://github.com/TongmingLAIC/KeeCo/pull/549) | fix(office): 修复 Word 分隔线菜单、文末输入和 Enter 交互 | MERGED | 234 | 29 |
| [#555](https://github.com/TongmingLAIC/KeeCo/pull/555) | feat(office): distinguish dash-dot styles and lower all Word underlines | MERGED | 180 | 26 |
| [#561](https://github.com/TongmingLAIC/KeeCo/pull/561) | fix(office): 保持符号窗口打开并支持连续插入 | MERGED | 220 | 90 |
| [#587](https://github.com/TongmingLAIC/KeeCo/pull/587) | fix(types): align test fixtures with current runtime contracts | MERGED | 33 | 14 |
| [#601](https://github.com/TongmingLAIC/KeeCo/pull/601) | fix(office): enable PPT soft-break editing and live preview | MERGED | 1147 | 59 |
| [#620](https://github.com/TongmingLAIC/KeeCo/pull/620) | fix(office): 支持页眉页脚页码设置与取消，修复渲染和分节保留 | MERGED | 878 | 100 |
| [#621](https://github.com/TongmingLAIC/KeeCo/pull/621) | 调整 PPT 大纲导航并精简会话工作区侧栏 | MERGED | 137 | 111 |
| [#677](https://github.com/TongmingLAIC/KeeCo/pull/677) | fix(desktop): avoid startup timeout when backend becomes ready at deadline | MERGED | 73 | 4 |
| [#680](https://github.com/TongmingLAIC/KeeCo/pull/680) | fix(desktop): 隐藏控制台和平台管理入口 | MERGED | 47 | 9 |
| [#688](https://github.com/TongmingLAIC/KeeCo/pull/688) | fix(models): 统一供应商接入弹窗滚动并调整滚动条间距 | MERGED | 13 | 2 |
| [#689](https://github.com/TongmingLAIC/KeeCo/pull/689) | fix(session): prevent sidebar agent badges from overlapping titles | MERGED | 88 | 8 |
| [#705](https://github.com/TongmingLAIC/KeeCo/pull/705) | fix(desktop): run the npm build steps on Windows hosts | MERGED | 11 | 2 |
| [#759](https://github.com/TongmingLAIC/KeeCo/pull/759) | docs: add Windows Android build skill and document the first build steps | MERGED | 666 | 1 |
| [#799](https://github.com/TongmingLAIC/KeeCo/pull/799) | 修复 Windows 覆盖安装与解压的长路径失败 | MERGED | 281 | 0 |
| [#867](https://github.com/TongmingLAIC/KeeCo/pull/867) | sync: merge dev into main | CLOSED | 12228 | 1738 |
| [#868](https://github.com/TongmingLAIC/KeeCo/pull/868) | sync: merge dev into main (resolved) | MERGED | 12224 | 1738 |
| [#934](https://github.com/TongmingLAIC/KeeCo/pull/934) | fix(office): guard layer selection and repair slide zoom test | MERGED | 52 | 12 |
| [#986](https://github.com/TongmingLAIC/KeeCo/pull/986) | docs: prefer main as the default PR target | MERGED | 2 | 2 |
| [#987](https://github.com/TongmingLAIC/KeeCo/pull/987) | chore: sync main into dev | CLOSED | 2179 | 93 |
| [#988](https://github.com/TongmingLAIC/KeeCo/pull/988) | docs: prefer main as the default PR target | MERGED | 2 | 2 |
| [#989](https://github.com/TongmingLAIC/KeeCo/pull/989) | chore: sync dev into main | MERGED | 14210 | 1525 |
| [#991](https://github.com/TongmingLAIC/KeeCo/pull/991) | fix(office): finish shared control migration in print previews | MERGED | 211 | 239 |
| [#992](https://github.com/TongmingLAIC/KeeCo/pull/992) | chore: centralize shared agent skills | MERGED | 9 | 0 |
| [#993](https://github.com/TongmingLAIC/KeeCo/pull/993) | fix(client): build shared UI types before typecheck | MERGED | 3 | 0 |
| [#994](https://github.com/TongmingLAIC/KeeCo/pull/994) | docs: document prepared focused unit tests | MERGED | 2 | 0 |
| [#998](https://github.com/TongmingLAIC/KeeCo/pull/998) | Integrate rebased dev Office changes into main | MERGED | 1436 | 75 |

## 由 zjp-CN 合并或关闭的他人 PR（201）

统计只认 PR 的实际合并者或关闭者，不以 `reviewed-by` 或评论记录推断审查。合并 198 个，单独关闭未合并 3 个。

| PR | 标题 | 作者 | 结果 |
| ---: | --- | --- | --- |
| [#150](https://github.com/TongmingLAIC/KeeCo/pull/150) | fix(office): stop reporting a mixed font for mixed-script text | wangmiao0668000666 | 合并 |
| [#167](https://github.com/TongmingLAIC/KeeCo/pull/167) | fix(usage): reject malformed month instead of throwing a 500 | wangmiao0668000666 | 合并 |
| [#170](https://github.com/TongmingLAIC/KeeCo/pull/170) | feat(office): find and replace text across a presentation | wangmiao0668000666 | 合并 |
| [#172](https://github.com/TongmingLAIC/KeeCo/pull/172) | feat(office): PPT 项目符号、数字编号与缩进 | wangmiao0668000666 | 合并 |
| [#191](https://github.com/TongmingLAIC/KeeCo/pull/191) | fix(office): 修复 TypeScript 6 拒绝的冗余空值合并，恢复 Build client | wangmiao0668000666 | 合并 |
| [#203](https://github.com/TongmingLAIC/KeeCo/pull/203) | feat(office): 接通 PPT 工具栏的表格、图表、配色与形状插入 | wangmiao0668000666 | 合并 |
| [#207](https://github.com/TongmingLAIC/KeeCo/pull/207) | fix: restore clean dev checks | zhangguiping-xydt | 合并 |
| [#214](https://github.com/TongmingLAIC/KeeCo/pull/214) | Apply Word page settings through the kernel setPageLayout command | wangmiao0668000666 | 合并 |
| [#218](https://github.com/TongmingLAIC/KeeCo/pull/218) | fix: migrate workflow import and office chrome styles to KeeCo design tokens | zhangguiping-xydt | 合并 |
| [#219](https://github.com/TongmingLAIC/KeeCo/pull/219) | feat(office): wire the PDF reading zoom controls | wangmiao0668000666 | 合并 |
| [#226](https://github.com/TongmingLAIC/KeeCo/pull/226) | feat(office): merge and centre the selected cells from the sheet toolbar | wangmiao0668000666 | 合并 |
| [#240](https://github.com/TongmingLAIC/KeeCo/pull/240) | feat(office): choose cell vertical alignment from the sheet toolbar | wangmiao0668000666 | 合并 |
| [#241](https://github.com/TongmingLAIC/KeeCo/pull/241) | feat(office): toggle percent and thousands number formats from the sheet toolbar | wangmiao0668000666 | 合并 |
| [#242](https://github.com/TongmingLAIC/KeeCo/pull/242) | feat(office): set row height and column width from the sheet view menu | wangmiao0668000666 | 合并 |
| [#243](https://github.com/TongmingLAIC/KeeCo/pull/243) | feat(office): toggle XLSX auto-filter ranges | wangmiao0668000666 | 合并 |
| [#244](https://github.com/TongmingLAIC/KeeCo/pull/244) | feat(office): sort the selected sheet range by its first column | wangmiao0668000666 | 合并 |
| [#245](https://github.com/TongmingLAIC/KeeCo/pull/245) | feat(office): insert SUM, AVERAGE, COUNT, MAX and MIN from the function menu | wangmiao0668000666 | 合并 |
| [#246](https://github.com/TongmingLAIC/KeeCo/pull/246) | feat(office): zoom the sheet grid from the view menu | wangmiao0668000666 | 合并 |
| [#247](https://github.com/TongmingLAIC/KeeCo/pull/247) | fix(office): accept an empty font name in the xlsx style guard test | wangmiao0668000666 | 合并 |
| [#248](https://github.com/TongmingLAIC/KeeCo/pull/248) | feat(office): hide or show sheet gridlines from the view menu | wangmiao0668000666 | 合并 |
| [#249](https://github.com/TongmingLAIC/KeeCo/pull/249) | feat(office): insert a chart over the selected sheet range | wangmiao0668000666 | 合并 |
| [#261](https://github.com/TongmingLAIC/KeeCo/pull/261) | fix(office): unmerge the merged blocks that contain the selection | jokemanfire | 合并 |
| [#264](https://github.com/TongmingLAIC/KeeCo/pull/264) | fix(contracts): truncate user-facing titles without splitting surrogate pairs | xialonglee | 合并 |
| [#266](https://github.com/TongmingLAIC/KeeCo/pull/266) | fix(office): absorb the merged blocks a new merge range covers | jokemanfire | 合并 |
| [#268](https://github.com/TongmingLAIC/KeeCo/pull/268) | fix(office): preserve styles when merging cells | zhangguiping-xydt | 合并 |
| [#274](https://github.com/TongmingLAIC/KeeCo/pull/274) | fix(kee): 修复首页对话输入框重复聚焦边框 | 110013873 | 合并 |
| [#293](https://github.com/TongmingLAIC/KeeCo/pull/293) | fix(files): keep the PPT status bar on the bottom edge | zhangguiping-xydt | 合并 |
| [#315](https://github.com/TongmingLAIC/KeeCo/pull/315) | feat(office): restyle an existing Excel table | wangmiao0668000666 | 合并 |
| [#317](https://github.com/TongmingLAIC/KeeCo/pull/317) | feat(office): hide and show sheet rows from the view menu | wangmiao0668000666 | 合并 |
| [#319](https://github.com/TongmingLAIC/KeeCo/pull/319) | feat(office): replace matching sheet cells from the find panel | wangmiao0668000666 | 合并 |
| [#323](https://github.com/TongmingLAIC/KeeCo/pull/323) | feat(office): fit sheet rows to their wrapped text | wangmiao0668000666 | 合并 |
| [#325](https://github.com/TongmingLAIC/KeeCo/pull/325) | feat(office): offer the common Excel number formats | wangmiao0668000666 | 合并 |
| [#326](https://github.com/TongmingLAIC/KeeCo/pull/326) | fix(office): keep layout prompt text off rendered slides | hburaylee | 合并 |
| [#327](https://github.com/TongmingLAIC/KeeCo/pull/327) | feat(office): make the sheet sort header optional | ZengWen-DT | 合并 |
| [#328](https://github.com/TongmingLAIC/KeeCo/pull/328) | fix(office): explain why merging populated cells is blocked | ZengWen-DT | 关闭 |
| [#329](https://github.com/TongmingLAIC/KeeCo/pull/329) | fix(office): preserve identifiers when reordering sheet rows | ZengWen-DT | 合并 |
| [#330](https://github.com/TongmingLAIC/KeeCo/pull/330) | fix(office): enforce the sheet paste limit while parsing | ZengWen-DT | 合并 |
| [#331](https://github.com/TongmingLAIC/KeeCo/pull/331) | fix(office): fit sheet columns to the widest line | ZengWen-DT | 合并 |
| [#333](https://github.com/TongmingLAIC/KeeCo/pull/333) | fix(office): preserve criteria when reapplying a sheet filter | ZengWen-DT | 合并 |
| [#348](https://github.com/TongmingLAIC/KeeCo/pull/348) | feat(office): move the sheet formula bar to the bottom edge | LiuwqGit | 合并 |
| [#350](https://github.com/TongmingLAIC/KeeCo/pull/350) | fix(office): render zero-extent lines and honor dash presets | jokemanfire | 合并 |
| [#359](https://github.com/TongmingLAIC/KeeCo/pull/359) | fix(kee): keep the home focus ring off the composer input | xialonglee | 合并 |
| [#362](https://github.com/TongmingLAIC/KeeCo/pull/362) | feat(office): rename and delete worksheets that carry formulas | LiuwqGit | 合并 |
| [#376](https://github.com/TongmingLAIC/KeeCo/pull/376) | feat(office): color Excel worksheet tabs | wangmiao0668000666 | 合并 |
| [#381](https://github.com/TongmingLAIC/KeeCo/pull/381) | chore: preserve source receipt bytes on Windows checkouts | ly85206559 | 合并 |
| [#382](https://github.com/TongmingLAIC/KeeCo/pull/382) | fix(build): retry transient Windows bundle directory locks | ly85206559 | 合并 |
| [#383](https://github.com/TongmingLAIC/KeeCo/pull/383) | fix(session): retain recently polled preview buffers | ly85206559 | 合并 |
| [#384](https://github.com/TongmingLAIC/KeeCo/pull/384) | fix(model-adapters): support all SSE line endings | ly85206559 | 合并 |
| [#385](https://github.com/TongmingLAIC/KeeCo/pull/385) | fix(model-adapters): distinguish stream disconnects from deadlines | ly85206559 | 合并 |
| [#386](https://github.com/TongmingLAIC/KeeCo/pull/386) | fix(ci): normalize Windows paths during impact discovery | ly85206559 | 合并 |
| [#387](https://github.com/TongmingLAIC/KeeCo/pull/387) | fix(video): honor provider Retry-After when polling | ly85206559 | 合并 |
| [#388](https://github.com/TongmingLAIC/KeeCo/pull/388) | fix(admin): keep cyclic team records visible | ly85206559 | 合并 |
| [#390](https://github.com/TongmingLAIC/KeeCo/pull/390) | docs(plugins): replace missing architecture references | ly85206559 | 合并 |
| [#397](https://github.com/TongmingLAIC/KeeCo/pull/397) | fix(model-adapters): release bounded response readers | ly85206559 | 合并 |
| [#398](https://github.com/TongmingLAIC/KeeCo/pull/398) | fix(model-gateway): refresh output limits without evicting other routes | ly85206559 | 合并 |
| [#399](https://github.com/TongmingLAIC/KeeCo/pull/399) | fix(acceptance): use the Node Headers global | ly85206559 | 合并 |
| [#400](https://github.com/TongmingLAIC/KeeCo/pull/400) | fix(monitor): stabilize observer dispatch during registration changes | ly85206559 | 合并 |
| [#401](https://github.com/TongmingLAIC/KeeCo/pull/401) | fix(artifacts): isolate in-memory reference snapshots | ly85206559 | 合并 |
| [#402](https://github.com/TongmingLAIC/KeeCo/pull/402) | fix(notifications): preserve in-memory receipt timestamp ordering | ly85206559 | 合并 |
| [#403](https://github.com/TongmingLAIC/KeeCo/pull/403) | refactor(automation): type normalized schedules by kind | ly85206559 | 合并 |
| [#404](https://github.com/TongmingLAIC/KeeCo/pull/404) | fix(client): preserve project refusals during read recovery | ly85206559 | 合并 |
| [#405](https://github.com/TongmingLAIC/KeeCo/pull/405) | fix(usage): claim in-memory non-model outbox facts by due time | ly85206559 | 合并 |
| [#406](https://github.com/TongmingLAIC/KeeCo/pull/406) | refactor(plugins): type the Session capability registration port | ly85206559 | 合并 |
| [#407](https://github.com/TongmingLAIC/KeeCo/pull/407) | refactor(client): type query fields against the transport contract | ly85206559 | 合并 |
| [#408](https://github.com/TongmingLAIC/KeeCo/pull/408) | fix(traces): validate retained archive envelopes consistently | ly85206559 | 合并 |
| [#409](https://github.com/TongmingLAIC/KeeCo/pull/409) | fix(artifacts): reclaim the oldest interrupted uploads first | ly85206559 | 合并 |
| [#410](https://github.com/TongmingLAIC/KeeCo/pull/410) | fix(client): merge adjacent insertions and replacements | ly85206559 | 合并 |
| [#411](https://github.com/TongmingLAIC/KeeCo/pull/411) | fix(acp): validate and bound configuration option projection | ly85206559 | 合并 |
| [#412](https://github.com/TongmingLAIC/KeeCo/pull/412) | fix(channels): classify malformed persisted payload envelopes | ly85206559 | 合并 |
| [#413](https://github.com/TongmingLAIC/KeeCo/pull/413) | fix(client): use creation dates for historical collaboration rows | ly85206559 | 合并 |
| [#414](https://github.com/TongmingLAIC/KeeCo/pull/414) | fix(contracts): retain fields across canonical locale aliases | ly85206559 | 合并 |
| [#415](https://github.com/TongmingLAIC/KeeCo/pull/415) | fix(files): keep generated copy names within the shared contract | ly85206559 | 合并 |
| [#417](https://github.com/TongmingLAIC/KeeCo/pull/417) | fix(redis): bound the complete initial handshake | ly85206559 | 合并 |
| [#421](https://github.com/TongmingLAIC/KeeCo/pull/421) | fix(tooling): resolve browser-owned paths consistently on Windows | ly85206559 | 合并 |
| [#422](https://github.com/TongmingLAIC/KeeCo/pull/422) | fix(asr): settle every outstanding event reader | ly85206559 | 合并 |
| [#423](https://github.com/TongmingLAIC/KeeCo/pull/423) | fix(contracts): support network URL validation without URL.parse | ly85206559 | 合并 |
| [#424](https://github.com/TongmingLAIC/KeeCo/pull/424) | refactor(interaction): discriminate inbound messages by lane | ly85206559 | 合并 |
| [#425](https://github.com/TongmingLAIC/KeeCo/pull/425) | refactor(channels): require one provider callback outcome | ly85206559 | 合并 |
| [#426](https://github.com/TongmingLAIC/KeeCo/pull/426) | fix(client): avoid displaying invalid context-window numbers | ly85206559 | 合并 |
| [#427](https://github.com/TongmingLAIC/KeeCo/pull/427) | fix(storage): preflight complete SQLite migration declarations | ly85206559 | 合并 |
| [#428](https://github.com/TongmingLAIC/KeeCo/pull/428) | fix(asr): normalize recognition modes before persistence | ly85206559 | 合并 |
| [#429](https://github.com/TongmingLAIC/KeeCo/pull/429) | fix(usage): retain exact small numeric catalog prices | ly85206559 | 合并 |
| [#430](https://github.com/TongmingLAIC/KeeCo/pull/430) | fix(interaction): refuse nonfinite coordinates before projection | ly85206559 | 合并 |
| [#432](https://github.com/TongmingLAIC/KeeCo/pull/432) | fix(interaction): release the replaced event subscription | ly85206559 | 合并 |
| [#433](https://github.com/TongmingLAIC/KeeCo/pull/433) | refactor(document): construct typed handoff records after validation | ly85206559 | 合并 |
| [#434](https://github.com/TongmingLAIC/KeeCo/pull/434) | fix(evaluation): recheck plugin ownership after recovery | ly85206559 | 合并 |
| [#435](https://github.com/TongmingLAIC/KeeCo/pull/435) | fix(model-adapters): preserve numbered preview API endpoints | ly85206559 | 合并 |
| [#436](https://github.com/TongmingLAIC/KeeCo/pull/436) | fix(plugin-platform): validate imported semantic versions | ly85206559 | 合并 |
| [#438](https://github.com/TongmingLAIC/KeeCo/pull/438) | refactor(config): resolve storage as a complete discriminated selection | ly85206559 | 合并 |
| [#440](https://github.com/TongmingLAIC/KeeCo/pull/440) | fix(channels): honor caller cancellation in Feishu delivery | ly85206559 | 合并 |
| [#454](https://github.com/TongmingLAIC/KeeCo/pull/454) | fix(office): consume whole sheet-name tokens when rewriting references | LiuwqGit | 合并 |
| [#455](https://github.com/TongmingLAIC/KeeCo/pull/455) | fix(office): drop the calcChain relationship when deleting a worksheet | LiuwqGit | 合并 |
| [#472](https://github.com/TongmingLAIC/KeeCo/pull/472) | perf(session): project the plugin catalog once per composition | jokemanfire | 关闭 |
| [#487](https://github.com/TongmingLAIC/KeeCo/pull/487) | fix(office): apply Word paper sizes other than A4 and Letter | zhangguiping-xydt | 合并 |
| [#489](https://github.com/TongmingLAIC/KeeCo/pull/489) | fix(office): resolve built-in Excel number formats in the sheet toolbar | zhangguiping-xydt | 合并 |
| [#493](https://github.com/TongmingLAIC/KeeCo/pull/493) | feat(office): reset Word text color to the inherited color | wangmiao0668000666 | 合并 |
| [#495](https://github.com/TongmingLAIC/KeeCo/pull/495) | fix(office): keep PPT replace-all disabled when a match splits a grapheme | zhangguiping-xydt | 合并 |
| [#504](https://github.com/TongmingLAIC/KeeCo/pull/504) | fix(tooling): clear the dev ESLint errors | ZengWen-DT | 合并 |
| [#505](https://github.com/TongmingLAIC/KeeCo/pull/505) | fix(office): preserve local line endings in source edits | ZengWen-DT | 合并 |
| [#512](https://github.com/TongmingLAIC/KeeCo/pull/512) | fix(docs): start the documentation bridge from paths with spaces | Alix-007 | 合并 |
| [#519](https://github.com/TongmingLAIC/KeeCo/pull/519) | feat(mcp): expose server resources to agents as read-only operations | jokemanfire | 合并 |
| [#525](https://github.com/TongmingLAIC/KeeCo/pull/525) | feat(office): support the eight Word underline line styles | wangmiao0668000666 | 合并 |
| [#531](https://github.com/TongmingLAIC/KeeCo/pull/531) | feat(office): insert a horizontal line from the Word insert menu | wangmiao0668000666 | 合并 |
| [#542](https://github.com/TongmingLAIC/KeeCo/pull/542) | fix(office): shrink 3D reference spans when deleting an endpoint worksheet | LiuwqGit | 合并 |
| [#543](https://github.com/TongmingLAIC/KeeCo/pull/543) | feat(session): add 打开本地文件夹 shortcut to project picker | wangmiao0668000666 | 合并 |
| [#553](https://github.com/TongmingLAIC/KeeCo/pull/553) | fix(desktop): raise native folder dialog above the browser in dev-browser mode | wangmiao0668000666 | 合并 |
| [#557](https://github.com/TongmingLAIC/KeeCo/pull/557) | feat(office): insert symbols into Word documents | wangmiao0668000666 | 合并 |
| [#562](https://github.com/TongmingLAIC/KeeCo/pull/562) | fix(office): keep external references intact and rewrite internal hyperlink targets | LiuwqGit | 合并 |
| [#570](https://github.com/TongmingLAIC/KeeCo/pull/570) | fix(office): align PPT text commands with soft-break and empty paragraphs | Alix-007 | 关闭 |
| [#577](https://github.com/TongmingLAIC/KeeCo/pull/577) | fix(office): select active mc:AlternateContent branch and avoid duplicate nested Word drawings | Alix-007 | 合并 |
| [#578](https://github.com/TongmingLAIC/KeeCo/pull/578) | fix(office): resolve multilevel Word list placeholders, lvlOverride, and extended formats | Alix-007 | 合并 |
| [#584](https://github.com/TongmingLAIC/KeeCo/pull/584) | feat(office): rename worksheets in workbooks with charts, tables and pivots | LiuwqGit | 合并 |
| [#595](https://github.com/TongmingLAIC/KeeCo/pull/595) | feat(office): 逐表返回工作表删除能力与具体原因，解除无关对象的全局锁定 | LiuwqGit | 合并 |
| [#597](https://github.com/TongmingLAIC/KeeCo/pull/597) | feat(office): rename sheet references in chart extensions, controls and links | LiuwqGit | 合并 |
| [#604](https://github.com/TongmingLAIC/KeeCo/pull/604) | feat(office): delete the objects a worksheet owns with the sheet | LiuwqGit | 合并 |
| [#614](https://github.com/TongmingLAIC/KeeCo/pull/614) | feat(office): rename internal hyperlink targets escaped as URI fragments | LiuwqGit | 合并 |
| [#635](https://github.com/TongmingLAIC/KeeCo/pull/635) | fix(office): preserve stored XLSX cell values when sorting rows | zhangguiping-xydt | 合并 |
| [#665](https://github.com/TongmingLAIC/KeeCo/pull/665) | feat(office): maintain worksheet titles in docProps/app.xml on rename | LiuwqGit | 合并 |
| [#667](https://github.com/TongmingLAIC/KeeCo/pull/667) | feat(office): 删除工作表时按生命周期回收透视表缓存 | LiuwqGit | 合并 |
| [#668](https://github.com/TongmingLAIC/KeeCo/pull/668) | fix(auth): coalesce idle background-scan audit rows | wangmiao0668000666 | 合并 |
| [#672](https://github.com/TongmingLAIC/KeeCo/pull/672) | fix(dev): fail fast on port conflicts and clean up service process groups | Cosica | 合并 |
| [#679](https://github.com/TongmingLAIC/KeeCo/pull/679) | fix(auth): keep local session recovery readable and preserve API errors | Cosica | 合并 |
| [#681](https://github.com/TongmingLAIC/KeeCo/pull/681) | fix(traces): preserve the hot trace when a legacy import wins the archive key | zhangguiping-xydt | 合并 |
| [#683](https://github.com/TongmingLAIC/KeeCo/pull/683) | fix(storage): verify the surviving SQLite snapshot before pruning backups | zhangguiping-xydt | 合并 |
| [#685](https://github.com/TongmingLAIC/KeeCo/pull/685) | feat(office): 删除工作表后按确定错误展示 #REF! 并向依赖传播 | LiuwqGit | 合并 |
| [#686](https://github.com/TongmingLAIC/KeeCo/pull/686) | fix(storage): 防止 PostgreSQL 迁移误删归档 schema 的数据 | zhangguiping-xydt | 合并 |
| [#694](https://github.com/TongmingLAIC/KeeCo/pull/694) | feat(plugins): 补全 GitHub、Gitee 与项目插件的清单声明 | EvanLee88 | 合并 |
| [#700](https://github.com/TongmingLAIC/KeeCo/pull/700) | fix(office): mark deferred sheet formulas in the read-only preview | LiuwqGit | 合并 |
| [#701](https://github.com/TongmingLAIC/KeeCo/pull/701) | feat(office): delete a chart data source worksheet like cell references | LiuwqGit | 合并 |
| [#703](https://github.com/TongmingLAIC/KeeCo/pull/703) | feat(office): keep a surviving pivot cache as a snapshot over its deleted source | LiuwqGit | 合并 |
| [#704](https://github.com/TongmingLAIC/KeeCo/pull/704) | fix(agenda): stop nested withDomain reinstalling the commit guard (#194) | wangmiao0668000666 | 合并 |
| [#707](https://github.com/TongmingLAIC/KeeCo/pull/707) | feat(office): maintain the query table lifecycle through a worksheet delete | LiuwqGit | 合并 |
| [#782](https://github.com/TongmingLAIC/KeeCo/pull/782) | fix(onboarding): scope saved credentials to endpoint path | SunnyShu0925 | 合并 |
| [#783](https://github.com/TongmingLAIC/KeeCo/pull/783) | fix(office): honor blank values in imported Excel filters | Alix-007 | 合并 |
| [#785](https://github.com/TongmingLAIC/KeeCo/pull/785) | fix(session): prefetch history when trackpad scrolling reverses | Alix-007 | 合并 |
| [#786](https://github.com/TongmingLAIC/KeeCo/pull/786) | fix(office): preserve linked Word headers and footers when inserting content | Alix-007 | 合并 |
| [#788](https://github.com/TongmingLAIC/KeeCo/pull/788) | fix(session): pause snapshot source lookup after history errors | Alix-007 | 合并 |
| [#790](https://github.com/TongmingLAIC/KeeCo/pull/790) | fix(preview): preserve numeric values and keys in JSON files | Alix-007 | 合并 |
| [#793](https://github.com/TongmingLAIC/KeeCo/pull/793) | fix(office): expose Word TOC update in the compact Reference menu | Alix-007 | 合并 |
| [#795](https://github.com/TongmingLAIC/KeeCo/pull/795) | fix(session): start queued task clocks at claim time | Alix-007 | 合并 |
| [#796](https://github.com/TongmingLAIC/KeeCo/pull/796) | fix(session): keep confirmed receipt identity across reload | SunnyShu0925 | 合并 |
| [#801](https://github.com/TongmingLAIC/KeeCo/pull/801) | fix(client): draw the mirrored half of the workspace-sidebar active icon | sunlit-deng | 合并 |
| [#805](https://github.com/TongmingLAIC/KeeCo/pull/805) | fix(execution-plane): keep truncated output on character boundaries | SunnyShu0925 | 合并 |
| [#808](https://github.com/TongmingLAIC/KeeCo/pull/808) | test(sessions): expect SQLite migration version 10 | Alix-007 | 合并 |
| [#809](https://github.com/TongmingLAIC/KeeCo/pull/809) | test(client): repair shared UI verification fixtures | Alix-007 | 合并 |
| [#810](https://github.com/TongmingLAIC/KeeCo/pull/810) | test(acceptance): decode native tool receipts for Meeting and Office | Alix-007 | 合并 |
| [#811](https://github.com/TongmingLAIC/KeeCo/pull/811) | chore(api): refresh the API coverage ledger | Alix-007 | 合并 |
| [#812](https://github.com/TongmingLAIC/KeeCo/pull/812) | test(session): use the inline document link in the browser fixture | Alix-007 | 合并 |
| [#814](https://github.com/TongmingLAIC/KeeCo/pull/814) | fix(office): keep native tool receipts in the working context | Alix-007 | 合并 |
| [#815](https://github.com/TongmingLAIC/KeeCo/pull/815) | fix(data): validate native tool results with receipt locators | Alix-007 | 合并 |
| [#817](https://github.com/TongmingLAIC/KeeCo/pull/817) | refactor(api): extract the web system surface into an assembly step | SunnyShu0925 | 合并 |
| [#818](https://github.com/TongmingLAIC/KeeCo/pull/818) | refactor(api): extract web composition domains from the monolithic root | xialonglee | 合并 |
| [#820](https://github.com/TongmingLAIC/KeeCo/pull/820) | feat(knowledge-subscription): knowledge subscription config and UI | WEB-05 | 合并 |
| [#829](https://github.com/TongmingLAIC/KeeCo/pull/829) | fix(model-settings): open full add-model dialog from services view | SunnyShu0925 | 合并 |
| [#832](https://github.com/TongmingLAIC/KeeCo/pull/832) | fix(client): bound the browser user-timing buffer | sunlit-deng | 合并 |
| [#835](https://github.com/TongmingLAIC/KeeCo/pull/835) | feat(office): identify, summarise and partially edit pivot sheets | wangmiao0668000666 | 合并 |
| [#836](https://github.com/TongmingLAIC/KeeCo/pull/836) | feat(office): insert a shape or text box into a Word document | wangmiao0668000666 | 合并 |
| [#838](https://github.com/TongmingLAIC/KeeCo/pull/838) | fix(client): restore the memory catalog page gutter | sunlit-deng | 合并 |
| [#839](https://github.com/TongmingLAIC/KeeCo/pull/839) | feat(office): Word 制表位与中文版式设置 | wangmiao0668000666 | 合并 |
| [#840](https://github.com/TongmingLAIC/KeeCo/pull/840) | feat(office): Word 样式窗格 | wangmiao0668000666 | 合并 |
| [#841](https://github.com/TongmingLAIC/KeeCo/pull/841) | feat(office): Word 拼音指南（ruby） | wangmiao0668000666 | 合并 |
| [#842](https://github.com/TongmingLAIC/KeeCo/pull/842) | feat(office): continue or restart Word numbered lists | wangmiao0668000666 | 合并 |
| [#843](https://github.com/TongmingLAIC/KeeCo/pull/843) | feat(office): add inline Word todo checkboxes | wangmiao0668000666 | 合并 |
| [#844](https://github.com/TongmingLAIC/KeeCo/pull/844) | feat(office): navigate PDF pages from the document outline | wangmiao0668000666 | 合并 |
| [#845](https://github.com/TongmingLAIC/KeeCo/pull/845) | feat(office): search inside a PDF without editing it | wangmiao0668000666 | 合并 |
| [#846](https://github.com/TongmingLAIC/KeeCo/pull/846) | feat(office): browse a PDF by page thumbnails | wangmiao0668000666 | 合并 |
| [#847](https://github.com/TongmingLAIC/KeeCo/pull/847) | feat(office): delete a worksheet's form control properties with the sheet | LiuwqGit | 合并 |
| [#853](https://github.com/TongmingLAIC/KeeCo/pull/853) | fix(office): satisfy exactOptionalPropertyTypes when clearing a Word checkbox | LiuwqGit | 合并 |
| [#854](https://github.com/TongmingLAIC/KeeCo/pull/854) | fix(office): write a valid lvlText for decimalZero list numbering | LiuwqGit | 合并 |
| [#856](https://github.com/TongmingLAIC/KeeCo/pull/856) | test(sessions): expect schema v10 in the thermal index suite | LiuwqGit | 合并 |
| [#860](https://github.com/TongmingLAIC/KeeCo/pull/860) | fix(office): route shared controls past the client boundary guards | LiuwqGit | 合并 |
| [#864](https://github.com/TongmingLAIC/KeeCo/pull/864) | fix(ci): run client guards on plugin-only pull requests | SunnyShu0925 | 合并 |
| [#869](https://github.com/TongmingLAIC/KeeCo/pull/869) | fix(office): omit the checkbox key instead of writing undefined | jokemanfire | 合并 |
| [#870](https://github.com/TongmingLAIC/KeeCo/pull/870) | test(sessions): track the latest sessions schema step | jokemanfire | 合并 |
| [#873](https://github.com/TongmingLAIC/KeeCo/pull/873) | fix(office): serialize Excel dropdown values as one inline list | Alix-007 | 合并 |
| [#874](https://github.com/TongmingLAIC/KeeCo/pull/874) | fix(office): preserve Excel conditional formatting priorities | Alix-007 | 合并 |
| [#875](https://github.com/TongmingLAIC/KeeCo/pull/875) | fix(office): resolve imported Excel pivot relationships by XML attributes | Alix-007 | 合并 |
| [#877](https://github.com/TongmingLAIC/KeeCo/pull/877) | fix(office): report PDF matches without a phantom index | Alix-007 | 合并 |
| [#878](https://github.com/TongmingLAIC/KeeCo/pull/878) | fix(office): keep PDF outline entries below blank groups | Alix-007 | 合并 |
| [#879](https://github.com/TongmingLAIC/KeeCo/pull/879) | fix(office): preserve editing slide after slideshow | Alix-007 | 合并 |
| [#880](https://github.com/TongmingLAIC/KeeCo/pull/880) | fix(office): toggle Word todo checkboxes from the draft | Alix-007 | 合并 |
| [#881](https://github.com/TongmingLAIC/KeeCo/pull/881) | fix(projects): reload the current revision in binary file tabs | Alix-007 | 合并 |
| [#882](https://github.com/TongmingLAIC/KeeCo/pull/882) | fix(projects): format JSON previews with a UTF-8 byte order mark | Alix-007 | 合并 |
| [#883](https://github.com/TongmingLAIC/KeeCo/pull/883) | fix(session): restore drafts after saving queued edits | Alix-007 | 合并 |
| [#884](https://github.com/TongmingLAIC/KeeCo/pull/884) | fix(session): time queued advances from run admission | Alix-007 | 合并 |
| [#885](https://github.com/TongmingLAIC/KeeCo/pull/885) | fix(models): display API diagnostics when model discovery fails | Alix-007 | 合并 |
| [#886](https://github.com/TongmingLAIC/KeeCo/pull/886) | fix(genui): keep the decision panel identity on unchanged polls | SunnyShu0925 | 合并 |
| [#889](https://github.com/TongmingLAIC/KeeCo/pull/889) | refactor(api): extract request identity from the composition root | xialonglee | 合并 |
| [#892](https://github.com/TongmingLAIC/KeeCo/pull/892) | refactor(api): extract identity assembly from the composition root | xialonglee | 合并 |
| [#893](https://github.com/TongmingLAIC/KeeCo/pull/893) | Keep a refused image-host question within the popup limit | ly85206559 | 合并 |
| [#894](https://github.com/TongmingLAIC/KeeCo/pull/894) | Cap video poll retries when Retry-After is far in the future | ly85206559 | 合并 |
| [#895](https://github.com/TongmingLAIC/KeeCo/pull/895) | Add the chat version prefix when an isolated model relay base has none | ly85206559 | 合并 |
| [#897](https://github.com/TongmingLAIC/KeeCo/pull/897) | refactor(api): extract model catalog assembly from the composition root | xialonglee | 合并 |
| [#943](https://github.com/TongmingLAIC/KeeCo/pull/943) | fix(artifacts): normalize S3 endpoint/prefix paths and decode multipart markers | zhangguiping-xydt | 合并 |
| [#979](https://github.com/TongmingLAIC/KeeCo/pull/979) | feat(office): draw a diagonal line across a spreadsheet cell | wangmiao0668000666 | 合并 |
| [#980](https://github.com/TongmingLAIC/KeeCo/pull/980) | feat(office): set a spreadsheet's default row height | wangmiao0668000666 | 合并 |
| [#981](https://github.com/TongmingLAIC/KeeCo/pull/981) | feat(office): set a spreadsheet's default column width | wangmiao0668000666 | 合并 |
| [#982](https://github.com/TongmingLAIC/KeeCo/pull/982) | feat(office): set a spreadsheet's print orientation | wangmiao0668000666 | 合并 |
| [#983](https://github.com/TongmingLAIC/KeeCo/pull/983) | feat(office): set a spreadsheet's page margins | wangmiao0668000666 | 合并 |
| [#984](https://github.com/TongmingLAIC/KeeCo/pull/984) | feat(office): choose whether a spreadsheet prints grid lines and headings | wangmiao0668000666 | 合并 |
| [#985](https://github.com/TongmingLAIC/KeeCo/pull/985) | feat(office): set a spreadsheet's print scale | wangmiao0668000666 | 合并 |
