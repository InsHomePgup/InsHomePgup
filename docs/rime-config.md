# Rime 小狼毫输入法配置

## 文件说明

| 文件 | 作用 |
|---|---|
| `default.custom.yaml` | 方案列表，当前启用自然码双拼 |
| `double_pinyin.custom.yaml` | 双拼行为配置（关闭全拼展开、关闭候选项拼音注释） |
| `weasel.custom.yaml` | 小狼毫外观主题 |

## 使用步骤

1. 安装[小狼毫](https://github.com/rime/weasel)和[雾凇拼音](https://github.com/iDvel/rime-ice)
2. 将上述三个 `*.custom.yaml` 文件复制到 `%APPDATA%\Rime\`
3. 右键系统托盘小狼毫图标 → **重新部署**

## 自定义说明

- 所有修改都通过 `*.custom.yaml` 补丁实现，不修改原始 schema 文件，升级雾凇拼音后配置不会丢失
- 修改后需要重新部署才能生效