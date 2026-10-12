# CSS Token 规范

`theme.css` 通过 CSS 自定义属性（变量）定义主题的视觉风格。它是受限的 Token 声明文件，不是通用 CSS：上传时内核会解析该文件并按白名单校验，不符合规则的包会被拒绝。

## 允许的内容

- `:root { }` 块 — 亮色模式变量
- `.dark { }` 块 — 暗色模式变量
- 块内只有 `--*` 自定义属性声明

## 禁止的内容

| 禁止项                             | 原因                   |
| ---------------------------------- | ---------------------- |
| `url()`                            | 防止外部资源加载       |
| `@` 规则（`@import`、`@media` 等） | 防止条件加载           |
| 选择器（除 `:root` 和 `.dark`）    | 主题是配置不是代码     |
| `expression()`                     | 防止表达式注入         |
| `</`                               | 防止 HTML 注入         |
| 注释 `/* */`                       | 解析时忽略，不影响校验 |

## 示例

```css
:root {
  --background: oklch(0.985 0.002 247);
  --foreground: oklch(0.21 0.006 247);
  --primary: oklch(0.6 0.12 250);
  --primary-foreground: oklch(0.985 0.002 247);
  --muted: oklch(0.955 0.005 247);
  --muted-foreground: oklch(0.5 0.008 247);
  --border: oklch(0.92 0.005 247);
  --success: oklch(0.62 0.08 155);
  --destructive: oklch(0.577 0.16 27.325);
  --radius: 0.625rem;
}

.dark {
  --background: oklch(0.17 0.006 250);
  --foreground: oklch(0.94 0.003 250);
  --primary: oklch(0.68 0.11 250);
  --primary-foreground: oklch(0.16 0.01 250);
  --muted: oklch(0.28 0.008 250);
  --muted-foreground: oklch(0.7 0.01 250);
  --border: oklch(1 0 0 / 10%);
}
```

变量名遵循 shadcn/ui 约定（`--background`、`--foreground`、`--primary`、`--muted-foreground`、`--destructive` 等），完整集合见内置 `default` 主题的 `theme.css`。

## 校验逻辑

`validateThemeCss` 用 `css-tree` 解析文件并逐节点检查：

1. 解析 `theme.css`。出现解析错误（未闭合的块、游离 token 等）直接判定为非法。
2. 顶层只允许规则节点，`@` 规则和其它选择器都会导致失败。
3. 每条顶层规则的选择器必须严格等于 `:root` 或 `.dark`。
4. 规则块内只允许声明节点：属性名必须以 `--` 开头，且值不能为空。
5. 值中不能出现 `url(`、`@`、`expression(`、`</`（不区分大小写），也不能包含反斜杠 `\`，以防 `\75rl(` 这类转义绕过。

空文件合法。

## 大小限制

`theme.css` 最大 64 KB。

## 引用方式

前端通过 `GET /themes/:id/theme.css` 获取主题 CSS，并以 `<link rel="stylesheet">` 注入页面。Token 在前端映射为 Tailwind 语义类，组件用 `bg-primary`、`text-muted-foreground` 等类名消费；需要直接取值时使用 `var(--primary)` 这类变量名，而不是 `var(--color-primary)`。

## 暗色模式

亮色变量写在 `:root`，暗色变量写在 `.dark`。前端由 next-themes 按 `attribute="class"`、`defaultTheme="system"` 在 `<html>` 上切换 `dark` 类，`.dark` 块中的同名变量随之覆盖 `:root`。`supportsDarkMode` 目前只是清单能力标记，不参与切换逻辑。
