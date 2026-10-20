# 主题清单

`theme.json` 是主题的元数据文件，必须存在于 ZIP 根目录。

## 完整示例

```json
{
  "id": "my-theme",
  "name": "我的主题",
  "version": "1.0.0",
  "description": "一个自定义主题",
  "author": "StackPanel",
  "supportsDarkMode": true
}
```

## 字段详解

| 字段               | 必填 | 类型     | 说明                                                       |
| ------------------ | ---- | -------- | ---------------------------------------------------------- |
| `id`               | ✅   | string   | 主题唯一标识，`/^[a-z0-9_-]{1,64}$/`                       |
| `name`             | ✅   | string   | 主题显示名称                                               |
| `version`          | ✅   | string   | semver 版本号                                              |
| `description`      | —    | string   | 主题描述                                                   |
| `author`           | —    | string   | 作者                                                       |
| `supportsDarkMode` | —    | boolean  | 声明支持暗色（当前仅作能力标记，暗色切换由前端主题驱动）   |
| `locales`          | —    | string[] | 随包提供的界面语言（BCP 47，如 `zh-CN`）                   |
| `assets`           | —    | object   | 品牌资源相对路径：`{ logo?, favicon? }`，经 `/themes/:id/assets/*` 提供 |

## id 规则

- 格式：`/^[a-z0-9_-]{1,64}$/`（小写字母、数字、下划线、短横线）
- **`default` 是保留 ID**，第三方主题不可使用
- 通过 `/admin/themes` 直接上传 ZIP 时，ID 已存在会返回 409（不允许覆盖安装）；升级走市场安装通道（`POST /market/admin/themes/:id/install`，由内置插件 `market` 提供）

## 版本管理

`version` 遵循 semver 规范。数据库 `themes` 表的 `version` 在安装时从清单写入，管理后台显示该值。
