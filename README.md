# Cpp-Input-Guard

An Obsidian plugin that keeps Markdown syntax out of the way of C++ notes. It escapes trigger characters as you type or paste, and can repair notes you have already written — while leaving code blocks, inline code and genuine link syntax untouched.

中文版见本文件下半部分（Chinese version below）。

## The problem

Markdown gives a second meaning to characters C++ uses constantly.

| You write | Markdown sees | Result |
| --- | --- | --- |
| `greater<int>` | an unclosed HTML tag | everything after it is swallowed into the element |
| `arr[5]`, `[note]` | the start of a link | the brackets vanish, or become a link to nowhere |
| `#include <iostream>` | a tag | `#include` is collected into the tag pane |
| `a == b` | a highlight span | everything between the two `==` is highlighted |
| `a*b*c`, `int** p` | emphasis | the asterisks turn into italic / bold |
| `"C:\\path"` | an escape sequence | the backslash silently eats the next character |

## Installation

1. Download `main.js`, `manifest.json` and `versions.json` from the [latest release](../../releases/latest).
2. Put them in `<vault>/.obsidian/plugins/cpp-input-guard/`.
3. Settings → Community plugins → Refresh → enable **Cpp-Input-Guard**.

Or add `Yaki-Blake/Cpp-Input-Guard` as a beta plugin via BRAT.

Requires Obsidian 1.4.0+. Plain JavaScript — `main.js` is the finished artifact — no build step, desktop and mobile.

## Escaping rules

| You type | Editor writes | Notes |
| --- | --- | --- |
| `<` | `\<` | `a < b`, `x <= y`, `<3` are left alone |
| `[` | `\[` | keeps `[text](url)`, `[[wikilink]]`, `[^footnote]`, and GFM task boxes `- [ ]`; escapes subscripts such as `arr[5]` |
| `*` | `\*` | no space after it → escaped, so `int* p`, `int** pp`, `char* s`, `a*b*c`, `O(n*n!)` never become emphasis. A line-leading `* ` (star **plus space**) is treated as a list bullet and left alone |
| `_` | `\_` | escaped only where it is *not* part of an identifier; `my_var`, `_private`, `__init__`, `MAX_SIZE` stay untouched |
| `\` | `\\` | the backslash becomes literal instead of an escape character |
| `==` | `\==` | `===` still highlights, so deliberate highlighting works |
| `#` | `\#` | **only the 14 preprocessor directives.** `#include`, `#define`, `#pragma once` get escaped so they never reach the tag pane. `# Heading` stays a heading, and `#popcount` / `#笔记` stay **real clickable tags** — write them, keep them, delete them, your call. Two more ways to opt out: a whitelist field, and *Release the `#word` at the cursor* |

Nothing inside fenced code blocks (``` / ~~~), inline code or YAML frontmatter is touched, and pasted text goes through the same rules.

**1.15.0 — "inside a code block" now means what you expect.** Before this release only a **flush-left** ``` / ~~~ counted, so typing inside these still got escaped:

- a fence inside a list item (`- example` then an indented ```)
- a fence inside a blockquote (`> ```cpp`)
- a 4-space or tab **indented code block** (no fence at all)

One line-by-line state machine now decides, and typing, pasting and both repair commands share it — so nothing gets skipped while you type and rewritten by *Repair* later. Inline code was fixed too: `` ``a`b`` `` splits correctly, and an unclosed `` ` `` at the cursor counts as code until you close it, instead of escaping the first `[` you type inside it.

**The 14 directives:** `include` `import` `define` `undef` `pragma` `line` `error` `warning` `ifdef` `ifndef` `endif` `elif` `else` `if`

### Making `#` yours again

1.13 escaped *every* `#` that wasn't followed by a space, which also swallowed genuine tags, and the change handler re-added the backslash on the next keystroke — you could not delete it. 1.14 fixes both:

- **Scope dropdown** (default *Directives only*): `Do not escape` / `Directives only` / `Everything (legacy)`.
- **Whitelist** — one word per line (`builtin_popcountll`, `popcount`, …); those words are never escaped in any scope.
- **Manual deletion sticks** — if you turn `\#popcount` back into `#popcount` yourself, the plugin learns that word and leaves it alone from then on. Toggle *Respect manually removed backslashes* off to get the old re-escaping.
- **Command** *Release the `#word` at the cursor* — removes the backslash right there and whitelists the word in one step.
- **Clean up over-escaping** now also converts `\#popcount` → `#popcount` (directives stay escaped), and repairs broken frontmatter such as `tags: \[C++, STL]`.

## Commands

Open the command palette (`Ctrl/Cmd + P`) and search for **repair**:

| Command | What it does |
| --- | --- |
| Toggle: bracket input protection | master switch for interception |
| Repair current note | escapes the note you are editing |
| Repair current file (works in Reading view) | works in any view mode |
| Repair entire vault | bulk repair, with a confirmation dialog |
| Escape Markdown trigger characters in selection | selection only |
| Restore current file from the most recent backup | rolls back to the newest backup |
| Restore a note from backup (open settings) | jumps to the restore panel |
| Clean up over-escaping (current note) | restores `\#` → `#` (tags only, directives stay), `\*\*bold\*\*` → `**bold**`, `- \[ ]` → `- [ ]`, paired `\==` → `==`, and broken frontmatter such as `tags: \[C++, STL]` |
| Clean up over-escaping (entire vault) | same, vault-wide, with a confirmation dialog and a backup first |
| Release the `#word` at the cursor | removes the backslash on the spot and whitelists that word permanently |

Repair is idempotent (`\<` never gains a second backslash), skips code, and leaves `a < b` alone. A `<name>.md.bak-<timestamp>` copy is written before every repair.

## Settings

**Input protection** — master switch, `<`, `[`, preserve links, skip fenced blocks (fences, list/quote-nested fences and indented code blocks alike), skip inline code, escape on paste. All on by default.

**Markdown suppression** — enable hash handling, hash scope (do not escape / directives only / everything), hash whitelist, respect manually removed backslashes, released words (with a *Clear* button), disable italics (paired emphasis kept), disable underscore italics, highlight only on `===`, backslash is literal. Defaults: scope = *Directives only*, the rest on.

**Repair** — back up before repair (on), repair on open (off, because it writes to disk).

**Backups & restore** — pick a note → pick a version → Restore / Refresh.

**Other** — notice on load, notice on toggle (both on).

## Limitations

- Edit mode only (Source mode and Live Preview); existing notes need a repair run.
- Escaping rewrites the note source — one extra `\` per character. The rendered result is unchanged, but the raw text is less readable.
- Restoring a *Backslash is literal* setup: with that option on, a manually typed `\<` no longer escapes — write the backslash twice, or turn the setting off.
- Paired emphasis is detected per line with a look-alike of CommonMark's flanking rule, not Obsidian's own parser. Exotic nesting (`*a **b* c**`) may therefore be escaped where Obsidian would have rendered it. Escape it back, or turn *Disable italics* off.
- Code-block detection is a syntax-level approximation, not Obsidian's own parser: a fence indented inside a list is trusted up to the list's content indent plus three columns, and a lone 4-space line outside any list becomes an indented code block (that is what CommonMark says, but a hand-indented plain paragraph will be treated as code and left alone).
- YAML frontmatter is skipped by both typing and repair: `tags: [C++, STL]` stays valid. If an older version already broke it, *Clean up over-escaping* repairs the property block.
- Vault-wide repair scans every Markdown file, including any backup folder you keep inside the vault.
- Writing raw HTML such as `<div style="...">`? Turn the protection off first.

---

<a id="zh-cn"></a>

# Cpp-Input-Guard（C++ 输入保护）

Obsidian 插件：让 Markdown 语法不再干扰 C++ 笔记。输入与粘贴时自动转义触发符号，也能一键修复已写好的旧笔记——同时放过围栏代码块、行内代码和正常的链接语法。

## 解决的问题

Markdown 给很多 C++ 天天在用的符号赋予了第二重含义。

| 你写的 | Markdown 看到的 | 后果 |
| --- | --- | --- |
| `greater<int>` | 未闭合的 HTML 标签 | 后续同级内容全被吞进该元素 |
| `arr[5]`、`[note]` | 链接的起点 | 方括号消失，或变成指向空处的链接 |
| `#include <iostream>` | 标签 | `#include` 被收进标签面板 |
| `a == b` | 高亮定界符 | 两处 `==` 之间的内容整体变高亮 |
| `a*b*c`、`int** p` | 强调语法 | 星号变成斜体 / 粗体 |
| `"C:\\path"` | 转义序列 | 反斜杠悄悄吞掉后一个字符 |

## 安装

1. 从 [最新 Release](../../releases/latest) 下载 `main.js`、`manifest.json`、`versions.json`。
2. 放入 `<库>/.obsidian/plugins/cpp-input-guard/`。
3. 设置 → 第三方插件 → 刷新 → 启用 **Cpp-Input-Guard**。

也可用 BRAT 添加 `Yaki-Blake/Cpp-Input-Guard` 作为 beta 插件。

需要 Obsidian 1.4.0+。纯 JavaScript——`main.js` 即成品——无需构建，桌面端与移动端均可用。

## 转义规则

| 你输入 | 编辑器写入 | 说明 |
| --- | --- | --- |
| `<` | `\<` | `a < b`、`x <= y`、`<3` 一律放行 |
| `[` | `\[` | 保留 `[文字](地址)`、`[[双链]]`、`[^脚注]` 与 GFM 待办框 `- [ ]`；转义 `arr[5]` 这类下标 |
| `*` | `\*` | **后面没空格就转义**——`int* p`、`int** pp`、`char* s`、`a*b*c`、`O(n*n!)` 里的星号永远不会变成斜体 / 粗体。行首「`*` + 空格」是列表圆点，原样保留 |
| `_` | `\_` | 只在**不属于标识符**时转义；`my_var`、`_private`、`__init__`、`MAX_SIZE` 原样保留 |
| `\` | `\\` | 反斜杠按字面显示，不再吞字符 |
| `==` | `\==` | `===` 仍触发高亮，想高亮时照常用 |
| `#` | `\#` | **只拦那 14 个预处理指令词**：`#include`、`#define`、`#pragma once` 写成 `\#…`，不进标签库。`# 标题` 照常是标题；`#popcount`、`#笔记` 这类**真标签原样保留**——可以点、可以删、可以随便改 |

围栏代码块（``` / ~~~）、行内代码与 YAML 属性块内一律不处理；粘贴进正文的内容走同一套规则。

**1.15.0：「在代码块里」现在真的判得准了。** 此前只认**顶格**的 ``` / ~~~，下面这些写法在块里打字照样被转义：

- 列表项里的围栏（`- 例子` 下面缩进的 ```）
- 引用块里的围栏（`> ```cpp`）
- 4 空格 / 制表符缩进的**缩进代码块**（根本没有围栏）

现在由一台逐行状态机统一判定，打字、粘贴与两条修复命令共用同一份结果——不会出现「打字时跳过、之后一键修复又改回去」的前后不一致。行内代码也一并修好：`` ``a`b`` `` 能正确切分，光标处未闭合的 `` ` `` 到行尾都算代码，不会把你刚敲下开头反引号后要打的第一个 `[` 当场转义掉。

**14 个指令词：** `include` `import` `define` `undef` `pragma` `line` `error` `warning` `ifdef` `ifndef` `endif` `elif` `else` `if`

### 把 `#` 的控制权还给你

1.13 的规则是「`#` 后面不是空格就转义」，一刀切，真标签也一起被拦；而且内容变化检测每次都会重扫整行，你手动删掉的反斜杠在敲下一个字符时又被补回来——删不掉，也没法自己调整。1.14 把这四点补齐：

- **转义范围下拉框**（默认「仅预处理指令」）：不转义 / 仅预处理指令 / 全部（旧行为）。
- **白名单**：一行一个词（`builtin_popcountll`、`popcount`……），任何档位下都不转义。
- **手动删除会被记住**：你把 `\#popcount` 改回 `#popcount`，插件就学会这个词，之后不再补回来。想恢复旧行为，关掉「尊重手动删除的反斜杠」。
- **命令「放行光标所在的 #词」**：一步到位——就地删掉反斜杠 + 永久放行该词。
- **「清理过度转义」新增两项**：`\#popcount` → `#popcount`（指令词仍保持转义），以及修好被写坏的属性块 `tags: \[C++, STL]` → `tags: [C++, STL]`。

## 命令

命令面板（`Ctrl/Cmd + P`）搜 **repair**：

| 命令 | 作用 |
| --- | --- |
| 切换：括号输入保护 | 拦截总开关 |
| 修复当前笔记 | 转义正在编辑的笔记 |
| 修复当前文件（阅读模式也可用） | 任何视图模式都能用 |
| 修复整个库 | 批量修复，带确认弹窗 |
| 转义选区中的 Markdown 触发符号 | 只处理选中文字 |
| 从最近备份还原当前文件 | 回滚到最新备份 |
| 选择笔记还原（打开设置） | 跳到还原面板 |
| 清理过度转义：还原被改坏的标签 / 强调 / 标题 / 待办（本笔记） | 把 `\#popcount`→`#popcount`（指令词仍保持转义）、`\#`→`#` 标题、`\*\*粗体\*\*`→`**粗体**`、`- \[ ]`→`- [ ]`、成对 `\==`→`==`、以及被写坏的 `tags: \[C++, STL]` 在本笔记里还原 |
| 清理过度转义：还原整个库 | 同上，整库执行，带确认弹窗且先备份 |
| 放行光标所在的 #词（永不转义） | 就地删掉反斜杠，并把该词永久加入放行名单 |

修复是幂等的（`\<` 不会变成 `\\<`），跳过代码块，`a < b` 不受影响。每次修复写盘前，先生成 `<原名>.md.bak-时间戳` 副本。

## 设置

**输入保护** —— 总开关、`<`、`[`、保留链接语法、跳过围栏代码块（围栏、列表与引用里嵌套的围栏、缩进代码块一视同仁）、跳过行内代码、粘贴时转义。默认全开。

**Markdown 抑制** —— 井号处理总开关、井号转义范围（默认「仅预处理指令」）、井号白名单、尊重手动删除的反斜杠、手动放行的词（带清空按钮）、禁用斜体（保留列表圆点）、禁用下划线斜体、仅 `===` 高亮、反斜杠字面化。

**修复** —— 修复前备份（开）、打开笔记时自动修复（关，因为会写盘）。

**备份与还原** —— 选笔记 → 选版本 → 还原 / 刷新。

**其他** —— 加载时提示、命令执行后提示（均开）。

## 限制

- 只作用于编辑模式（源码模式与实时预览）；老内容需跑一次修复。
- 转义会改写笔记源码——每个字符多一个 `\`。渲染结果不变，但原文可读性下降。
- 「反斜杠字面化」开启时，手动打的 `\<` 会失效——写两个反斜杠，或临时关掉该设置。
- 成对强调是按行用「近似 CommonMark 左右侧翼规则」判定的，不是 Obsidian 自己的解析器。像 `*a **b* c**` 这种跨界嵌套，可能被转义掉而 Obsidian 本可正常渲染；把它手动改回来，或关掉「禁用斜体」。
- 代码块判定是语法级近似，不是 Obsidian 自己的解析器：列表里缩进的围栏按「列表内容缩进 + 3 列」为上限信任；列表之外单独一行 4 空格会按 CommonMark 当作缩进代码块（规范就是如此，但手打缩进对齐的普通段落会被当成代码放过）。
- YAML frontmatter 现在会被跳过：`tags: [C++, STL]` 不再被改写；若旧版本已经写坏，跑一次「清理过度转义」即可修好属性块。
- 整库修复会扫描库里每一个 Markdown 文件，包括你放在库内的备份目录。
- 若你要特意写裸 HTML（如 `<div style="...">`），先用切换命令关掉保护。

---

## License / 许可

[Mozilla Public License 2.0](https://www.mozilla.org/en-US/MPL/2.0/)

## Changelog / 更新日志

- **1.15.0** — code blocks are finally recognised properly. The old rule only matched a fence sitting flush left, so **typing inside these still got escaped**: a fence nested in a list item or a blockquote, and a 4-space / tab **indented code block** (which has no fence at all). All four paths — typing, pasting, *Repair* and *Clean up over-escaping* — now share one line-by-line state machine (fence state, list content-indent stack, indented-code detection, blockquote prefix stripping), so a block skipped while you type can no longer be rewritten by a repair run afterwards. Inline code got the same treatment: backtick runs must close with an equal-length run (`` ``a`b`` `` no longer splits wrong), and an unclosed backtick at the cursor counts as code through end of line, so the first `[` or `<` you type after opening it is left alone.
- **1.14.0** — `#` is yours again. Four changes, all pointed at the same complaint: *forced transcription with no way to delete it or adjust it.*
  1. **Scope dropdown** replaces the one-size rule. Default *Directives only*: the 14 preprocessor words get `\#`, everything else — including real tags like `#popcount`, `#笔记`, `#builtin_popcountll` — is left alone, clickable and deletable. *Everything* restores the 1.13 behaviour; *Do not escape* leaves `#` entirely to you.
  2. **Whitelist** (one word per line) and a new command *Release the `#word` at the cursor*, so you can adjust per-word without touching the global setting.
  3. **Manual deletion sticks.** The change handler now compares the line against its previous frame: if you removed a backslash yourself, that word is remembered and never re-escaped. Previously it was re-added on the very next keystroke.
  4. **Clean up over-escaping** gained two conversions it was missing: `\#popcount` → `#popcount` (directives deliberately stay escaped) and repair of broken YAML frontmatter (`tags: \[C++, STL]` → `tags: [C++, STL]`). Frontmatter is now skipped by typing, pasting and repair alike, so the property block can no longer be corrupted.
- **1.13.0** — one rule for both markers: **look at the character after them.** `#` followed by a space (or end of line) is a heading and stays untouched — that is why `# 标题` renders at full size again. `#` followed by anything else is escaped, so `#include`, `#define`, `#pragma once` and `#tag` never reach the tag pane. Likewise `*` followed by a non-space is always escaped (`int** pp`, `a*b*c`), while a line-leading `* ` is a list bullet. Also fixed the directive check that only ever inspected the first `#` run on a line, so `## #include 详解` was missed.
- **1.12.1** — restored asterisk escaping everywhere: 1.11.0 had let *paired* asterisks through, which broke `int** pp` and `char** argv`. Underscores are escaped only where they are not part of an identifier, so `_private` and `__init__` survive.
- **1.12.0** — added the opposite direction: **Clean up over-escaping**, for notes earlier versions wrote into. It restores `\# Heading` → `# Heading`, `\*\*bold\*\*` → `**bold**`, `- \[ ]` → `- [ ]` and paired `\==` → `==`, per note or per vault, with a backup first. It is deliberately conservative: literal backslashes that are meant as C++ — `ListNode\* p`, `O(n\*n!)`, `minp\[p \* i]`, a lone `y % 4 \== 0` — are left exactly as they are.
- **1.11.0** — kept GFM task boxes `- [ ]` / `- [x]` as real checkboxes instead of turning them into `- \[ ]`.
- **1.9.1** — fixed a false positive: a directive inside inline code (`` `use #include to import` ``) is no longer escaped. Repair and paste ran the directive rule on the whole line before splitting off inline code, and typing escaped it the moment the closing backtick landed.
- **1.9.0** — renamed everything to `Cpp-Input-Guard`: the plugin ID is now `cpp-input-guard`, and the display name and the GitHub repository are `Cpp-Input-Guard`.
- **1.8.2** — renamed the plugin to `cpp-input-protection` so the display name matches the plugin ID and the repository; the load notice and the listing text follow.
- **1.8.1** — plugin description rewritten in English to match the English-first README. No functional change.
- **1.8.0** — directive list grew from 3 words to 14; a directive now matches after any whitespace, not only at a line start.
- **1.7.0** — added the **Backups & restore** section: pick a note and a version, restore without opening the note.
- **1.6.0** — added paste interception and the *Restore current file from the most recent backup* command.
- **1.5.0** — extended repair to `#`, `==`, `*` and `_`, plus automatic backup before every repair write.
- **1.4.0** — Markdown syntax suppression: directives no longer become tags, `==` no longer highlights, italics disabled while bullets survive, backslash made literal.
- **1.3.0** — added square-bracket protection; renamed from Angle Bracket Shield to C++ Input Protection.
- **1.0.0–1.2.2** — input interception, code awareness, selection escaping, repair commands, release workflow.
