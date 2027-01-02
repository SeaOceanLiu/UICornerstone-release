# UICornerstone v1.4.0 发布说明

- **版本**：v1.4.0
- **发布日期**：2027-01-02
- **Git tag**：`v1.4.0`（提交 `3afe719e1ffc09c06a4e9346325707afff18c14a`）
- **发布 DLL SHA256**：`18e28cd7e1eb058ec3abe29b8a984cf679006c788b0e718c12e13dcdae33cff0`

---

## 1. 版本概览

v1.4.0 是自 v1.3.0 以来的增量版本，完整纳入 2026-12 清单 51 条与 2027-01 清单 1 条 CR（共 **52 条 CR**，设计器/引擎双方均已 closed），重点包括：

- **组件系统完善**：通用内嵌部件 V2、组件实例 parts 递归/嵌套部件重放、叶 part 类型扩展（14 类内嵌部件与 `part-types` v2）、组件包/映射表与子视口隔离（CR20261228001）、组件实例整体缩放（CR20261216001）、组件模板/控件缺 `rect` 回退健壮性（CR20270101001）；
- **CodeEditor 与文本编辑增强**：独立 `code-editor` 控件（样式定义/span、gutter、当前行高亮、只读/性能缓存）、EditBox 体系统一 Undo/Redo、TextArea/CodeEditor Tab/Shift+Tab 空格缩进、等宽显示列（东亚宽字符=2 列）、大文本选区/文本测量快速路径、主题显式覆盖排除文本内容；
- **控件主题与交互批次（CR20261230001~30004 / CR20261231001）**：NumericUpDown 显式 7 色箭头体系与严格颜色解析；五宿主内建受管滚动条统一 `part-scroll-bar`（仅 `thickness`+4 色，移除 `scrollbar-thickness`）；ColorPicker 弹窗主题化与 `popup-bg` 优先级；MenuPanel 子菜单递归/挂接继承/菜单感知主题遍历/派生色/ContextMenu chrome 抑制；TextArea/CodeEditor 大圆角滚动条内缩与 GetPtr 受管厚度；
- **其它交互与质量项**：Binding 句柄/回调槽生命周期、ListView 表头/数据分层裁剪与 `header-height=0`、TabControl `trailingControl`/去指示条/悬浮溢出滚动/焦点环输入来源、WinFrame 标题/关闭按钮、Dialog 按钮顺序与样式、Splitter linked/事件、ContextMenu 首次置顶/位置持久化、Tooltip 体系、主题布尔/文字阴影、组件缺失 `rect` 兼容修复等。

---

## 2. 主要新能力与变更

### 2.1 组件系统与内嵌部件

- 通用内嵌部件 V2（`title-label`/`close-button`/`confirm-button`/`cancel-button`/`caption-label` 等）与 Button/CheckBox 内嵌 Label schema；内嵌字段优先，create/recreate 回放；叶 part 类型扩展至 CheckBox/EditBox/Image/Animation/Shape/Slider/NumericUpDown/ComboBox/TextArea/ProgressBar/ColorPicker，注册表 version 2。
- 组件实例 parts 递归暴露子组件公开 parts，实例按 `{parts:{...}}` 深合并覆盖；嵌套部件运行期在根 recreate、detach/reattach、id 变化时安全重放。
- 组件实例整体缩放：模板根 `type:"panel"` 且 `rect.w/h` 为有限正设计尺寸 `D` 时，按实例外框 `R` 推导缩放 `s_d = R/D`，内部按 `D` 布局后整体视觉/命中缩放；嵌套相乘；非 Panel/非法设计尺寸走旧回退；新增 C ABI `SetControlScale/GetControlScale` 与 Binding `SetScale*/GetScale*`；不新增 schema/PropertyNames 字段。
- 运行时组件包与映射表：标准 `.ccomp.json` + 可选 `.ccompmap.json` 独立加载到每个 `UIInstance`，严格校验/Unicode 名称表/SHA-256 内容指纹/子视口隔离；新增 C ABI 操作、只读访问器与释放函数及 Binding 封装。
- **CR20270101001**：`LayoutParser::parseControl()` 对缺 `rect` 的内建控件按 schema 约定补 `{0,0,0,0}` 并诊断（排除 4 类自带默认解析器；组件实例/槽根语义不变），消除 Debug `JSON_ASSERT`/Release 偶发访问冲突；`parseRect` 百分比非法/溢出/NaN/Inf 不抛异常并回退 0；无效根布局仍 `LoadLayout` 返回 0 并保留旧布局。

### 2.2 CodeEditor 与文本编辑

- 独立 `code-editor` 控件：可加载样式定义/span、行号 gutter、当前行高亮、选区/只读/IME、确定性性能计数与后端文本对象缓存；`test_cr_code_editor` 161/161；大文本程序化选区快速路径通过性能门禁。
- EditBox 体系统一文本 Undo/Redo（C ABI 9 新函数 + Binding `EditHistoryState`/`FocusInfo`；TextArea/CodeEditor 增量应用、256 步/8MiB 预算、合并/净零/选项路径语义）。
- TextArea/CodeEditor `tab-indent`/`tab-width`（Tab/Shift+Tab 空格制表位；属性/主题显式优先；UTF-8 码点边界规范化；性能门禁）。
- 等宽显示列（Unicode 15.0.0 宽度表，CJK=2 列；TextArea/CodeEditor 列宽/光标/选区/缩进统一）。
- 主题显式覆盖排除 `text` 内容，resize/ApplyTheme/RefreshResponsiveTheme/变体/classes/ClearThemeOverrides 保留 CodeEditor 文本/span/选区/光标/滚动。

### 2.3 控件主题与滚动条批次（CR20261230001~30004 / 31001）

- **NumericUpDown 7 色**：显式 `arrow`/`arrow-hover`/`arrow-pressed` + 新增 `arrow-bg`/`arrow-bg-hover`/`arrow-bg-pressed`/`arrow-separator`（默认=旧常量，无自动派生）；JSON/主题/C ABI/Binding 支持与读回；Builder `setArrowStyleColors`；严格颜色解析 `#RGB`/`#RRGGBB`/`#RRGGBBAA`/`{r,g,b,a}`，明确拒绝 4 位 `#RGBA`。
- **内建受管滚动条**：五宿主 TreeView/ListView/ComboBox/TextArea/CodeEditor 默认厚度 16/14/16/16/16，统一经设计 14 内嵌部件 `part-scroll-bar`（仅 `thickness`+4 色）与 GetPtr `scroll-bar`/`h-scroll-bar`/`list-scroll-bar` 管理；主题 `scroll-bar` 与 D6 class 生效、显式优先；彻底移除宿主/独立条 `scrollbar-thickness` 及 `kScrollbarThickness`/`kJsonScrollBarThickness`（PropertyNames 805），strict 校验拒绝并给迁移提示；ListView 双 pass 滚动范围/裁剪/滚轮统一。
- **ColorPicker 弹窗主题**：惰性构建/重建/打开自动 `ThemeRuntime::applySubtree` 主题化（缓存戳 runtime+generation+activeMedia+variant）；保留无主题 Slider 深色 track 兜底；弹窗内部 Label 移除硬编码默认灰；色块 `themeEligible=false`；`popup-bg` 支持字符串/对象并优先于 `dialog` 背景（内部显式覆盖保持打开态切主题）。
- **MenuPanel 子菜单主题**：面板级颜色/字体/行高比/阴影递归传播到子菜单；挂接继承；菜单感知主题遍历（MenuBar entries/MenuPanel items/submenus/控件级 ContextMenu）；MenuItem 快捷键/箭头/勾选按文本态与最终背景派生；ContextMenu 缓存戳/打开态/隐藏期主题与 chrome 强制抑制。
- **圆角滚动条（CR20261231001）**：TextArea/CodeEditor 滚动条 rect 按背景圆角口径内缩（`R/scaleX,R/scaleY`）；极端圆角长度≤0 隐藏并清偏移；`setFloatProperty(kCornerRadius)` 即时刷新 + 惰性 `syncCornerScrollBarInsets` 同步直接基类调用；与受管厚度/GetPtr 合并。

### 2.4 交互、Binding 与修复

- Binding 控件生命周期与回调槽：`MakeControlWithInstance` 同实例复用、失效/weak 过期清理、`DebugValidateHandle` 拒绝；回调槽按 `(instance, handle)` 隔离并在 `Destroy()` 清理；`dispatchToChild` 派发期保活与返回附着校验。
- ListView 表头/数据分层裁剪与 `header-height=0`；表头槽/行子控件裁剪与 tooltip 裁剪；运行时列宽 API；外部自绘表头示例与截图。
- TabControl `trailingControl` 尾部槽、去选中指示条与配色梯度、`tab-scrollbar-thumb-color` 硬改名、悬浮溢出滚动条、Tooltip/槽裁剪、焦点环输入来源显示（`focus-ring-always-visible`、`show-focus-ring`、`focusControl(byKeyboard)`）。
- Tooltip 通用体系（截断提示、主题 padding、子视口合成、控件级 `tooltip`、Provider/Settings）；WinFrame 标题/关闭按钮、Dialog/ConfirmPopup 按钮顺序/样式/尺寸/位置；Splitter linked 模式/边界/事件、ContextMenu 首次置顶与 `context-menu-id` 延迟绑定、AnimationEnded、Slider 圆角、placeholder 颜色跟随正文色、回调 self-cycle 修复、DestroyControl id 清理、Focus/IME/缩放/主题显式布尔/文字阴影等。

---

## 3. 兼容性与升级注意

- **PropertyNames 805**：相对 v1.3.0，NumericUpDown 新增 4 个箭头颜色键（+4），移除 `kScrollbarThickness`/`kJsonScrollBarThickness`（-2），净 +2；旧 `scrollbar-thickness` 属性/JSON 键已彻底移除，strict 校验报错并给迁移提示（设计器一次性脚本 `Temp/migrate_scrollbar_thickness.py`）；独立 ScrollBar 仅保留 `thickness`。
- **严格颜色解析**：声明式/主题颜色支持 `#RGB`（逐位双写）/`#RRGGBB`/`#RRGGBBAA` 与 `{r,g,b,a}` 对象（整数 0..255），4 位 `#RGBA`/非法/缺分量/越界值跳过保留默认；NumericUpDown 箭头默认无自动派生，亮/暗主题需显式声明 7 键。
- **组件缺 `rect` 语义**：除 `menu-bar`/`context-menu`/`splitter`/`tree-view` 保留既有历史默认外，缺 `rect` 的内建控件按 schema 默认 `{0,0,0,0}`（零尺寸不可见）并输出诊断；组件实例/槽根语义保持；无效根布局 `LoadLayout` 返回 0 保留旧布局。
- **Binding / C ABI**：新增接口均以追加符号方式提供，Binding/DynamicApi 对旧 DLL 缺符号安全降级；DLL/C++ Binding/宿主建议同批配套。PropertyNames 删除键后 C ABI/属性 API 对旧键返回 0。
- **主题显式与覆盖**：布局/C ABI 显式颜色/属性优先于主题（含 `popup-bg` 对象、滚动条厚度/颜色、NumericUpDown 7 色等）；主题显式覆盖排除文本内容 `text`；ColorPicker `popup-bg` 显式优先于 dialog 主题背景。
- **性能**：CodeEditor 大文本选区/文本测量快速路径与 EditBox Undo/Redo 元数据预算（256 步/8MiB）按设计报告；TextArea/CodeEditor Tab 缩进 20k 行/2MB 门禁通过。

---

## 4. 已知问题与后续项

- TreeView 大圆角/非等比缩放横条占位沿用既有 `scaleX` 口径（低优先级后续）；`UIContext::auxiliaryOwnedControls` 过期弱引用清理与 LayoutParser 警告按次去重登记后续低优先级。
- ColorPicker/Menu 自动像素探针未落地，当前由结构/属性断言 + 实际引擎截图（light/dark）人工验证替代；后续按需补自动化像素采样。
- ComboBox 打开态重建保留滚动偏移、关闭后重新打开重置 0（保持旧基线）；ListView 行子控件与滚动条带相交整体隐藏（对滚动条带非裁剪，跨表头边界由数据区裁剪显示）。
- 其余既有已知限制（raylib 单窗口/字体样式、SFML 置顶、Dialog/ContextMenu V1 项限制等）沿用 v1.3.0 说明；实际发布包以随附 release/docs 为准。

---

## 5. 验证

- 三后端核心 Release 构建通过：SDL3 / SFML / raylib（`make_release`）；
- SDL3 Debug 全量回归：**106 OK / 0 FAILED**（既有 105 项 + 新增 `test_cr_component_template_missing_rect` 35/35；首轮既有 `test_release_binding_probe` CR29001 偶发地址复用断言单独连续 6 次 154/154 通过，最终全量 106 OK）；
- 专项新测：`test_cr_numericupdown_arrow_theme` 14/14、`test_cr_embedded_scrollbar` 77/77、`test_cr_editor_corner_scrollbar` 54/54、`test_cr_colorpicker_popup_theme` 30/30、`test_cr_menu_submenu_theme` 38/38、`test_cr_component_template_missing_rect` 35/35、`test_cr_embedded_v2` 53/53、`test_cr_code_editor` 161/161；其余全量回归 0 FAILED；
- tools `ctest` Debug/Release：**84/84**（`layouts_strict` 含新增 `layouts/cr_component_missing_rect.json` strict PASS；schema selfcheck PASS）；
- `check_release_headers.py --submodule-root`：核心/`release/`/设计器 submodule 全部 `count=805` PASS；
- 发布包与同步：`release/` 与设计器 `subModules/UICornerstone`（除保留 `.git`/`LICENSE`/`README.md`）逐文件零差异；`docs/` 与 `release/docs/` 零差异；`docs/schema/` 与 `release/tools/schema/` 零差异；Release DLL SHA256/MD5 见下；
- 设计器集成（CR20270101001 交付构建）：同步子模块后 Debug/Release 重建零警告，`auto=2` 均 **1736/0**、`auto=1`/`auto=3` 通过，发布包重打包 `auto=1/2/3` 通过；v1.4.0 版本元数据重建后的新 DLL 需设计器同步新交付包后按同套用例复验。

### 5.1 发布产物哈希

- `UICornerstone.dll`：SHA256 `18e28cd7e1eb058ec3abe29b8a984cf679006c788b0e718c12e13dcdae33cff0` / MD5 `d1731749d7c152f67b47d0ca273da629`
- `UIBackend_sdl3.dll`：SHA256 `4b731611feaa1145ffa2104000accda47642f77c49ea5a784736a08e02ef9a27` / MD5 `109b8cfe03ee53b2e02c0dc93a494a32`
- `UIBackend_sfml.dll`：SHA256 `77ee40cb581ddebb01a79a263372790f0999cc2f04dab7eeda1de7b95b0fb458` / MD5 `08667cf1473b068f8d21aefd61722e63`
- `UIBackend_raylib.dll`：SHA256 `358712484529213da485f5dfa5e3e7b51375bd9974fcdb3a0e18abf0b2dad803` / MD5 `5b1fd3b5bb6b1fbec2d0c0da602f2890`

---

## 6. 相关文档

- [用户手册首页](../index.html)
- [声明式语法速查表](../appendix/declarative-syntax.html)
- [属性速查表](../appendix/properties.html)
- [C ABI 附录](../appendix/capi.html)
- [C++ Binding 附录](../appendix/binding.html)
- [组件系统](../advanced/components.html)
- [README](../../README.md)

**Full Changelog**: https://github.com/SeaOceanLiu/UICornerstone/compare/v1.3.0...v1.4.0
