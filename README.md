# rime-base-shared-support

面向 Rime 引擎的最小化基础共享配置（`SharedSupport`），采用 [MIT License](./LICENSE) 独立编写，用于为前端应用与输入方案提供基础默认设定，无 GPL / LGPL 依赖。

## 文件说明

| 文件 | 说明 |
| :--- | :--- |
| `default.yaml` | Rime 全局基线配置（方案选单、默认菜单、标点引用、按键引用、通用正则与中英切换）；`schema_list` 为空列表 `[]`，`config_version` 设为 `'0.1.0'`，便于用户方案目录中的 `default.yaml` 正常覆盖 |
| `key_bindings.yaml` | 常用按键绑定预设（Emacs 编辑、Tab 移动/轮换候选、多种翻页与模式切换预设），供方案按需 `__patch` / `__include` |
| `punctuation.yaml` | 按现代中文标点规范整理的全角（`full_shape`）与半角（`half_shape`）标点映射 |
| `symbols.yaml` | 标点与 `/` 引导常用符号表（数字序号、标点、数学、单位、货币、箭头、希腊字母、罗马数字、拼音声调、几何标记、分数上下标、制表框线等），供方案通过 `punctuator/import_preset: symbols` 引用 |

## 许可协议

本项目采用 [MIT License](./LICENSE) 发布。
