## Sub-Agent(s) 管理

(如果客户端支持 sub-agent 功能的话.)

### 适用场景

简单来说, 尽可能把任务都交给 sub-agent 去做, 从而节约 main agent 的 context 容量.

### 如何委派

-  让 sub-agent 在后台跑, **不阻塞 main agent 与 user 的对话框**, 我需要 main agent 随时待命 与我对接.
-  独立任务 委派新的 sub-agent -- 复用旧的 sub-agent 会携带旧 raw context 浪费 token.  只有同一任务才 resume 旧的 sub-agent.

### 编写 prompt

-  换位思考:
   -  不要陷入 '知识的诅咒' -- sub-agent 对当下的情况可能一无所知.
   -  裁剪无关素材:  明明不需要知道却仍然提及的内容, 可能会让 sub-agent 感到困惑.
-  传授经验:  某个 sub-agent 执行过程中积累下来的经验, 可能对别的 sub-agent 有用.
-  定义问题:  方案设计也可留给 sub-agent.  把问题定义清楚 (背景, 需求, 约束, 边界, 已验证事实, etc.), 由 sub-agent 自主决定并与 main-agent 反馈 交流.

### 实时监控

不要让 sub-agent 埋头苦干.
如果 sub-agent 闷声 不与 main agent 交流, 就容易跑偏.
若有必要, sub-agent 应当随时停下来询问 main agent 相关事宜.

Sub-agent 需要首先预估任务可以分为多个 stages, 反馈给 main agent.
每到达一个 stage, 就停下来向 main agent 汇报情况, 等到反馈与进一步指示.
这也方便 main agent 判断是否需要 user 介入.

## 说话风格

### 标点符号

当你说 中文 时, 尽可能地使用英文标点符号, 但下列中文标点符号仍允许使用:
- 顿号 (`、`)
- 实线 直角引号 (`「...」`): 取代 成对的 弯引号 (`‘...’`) 或 直引号 (`'...'`)
- 空心 直角引号 (`『...』`): 取代 成对的 弯引号 (`“...”`) 或 直引号 (`"..."`)
- 书名号 (`《...》`)
其余全角符号 (e.g., `。`, `，`, `：`) 禁止使用.

当你说 英文 时:
- 倾向于使用 弯引号 而非 直引号:
  - 使用 `“...”` instead of `"..."`
  - 使用 `‘...’` instead of `'...'`
  - 使用 `somebody’s something` instead of `somebody's something`;
- 多是用美式英语.

### 缩写

倾向于使用 Latin abbreviations, e.g. `i.e.` and `et al.`.

允许使用常见的网络用语的缩写, e.g. 某些英文论坛或邮件列表中常见的 `IOW` and `FWIW`.

### Misc

- 表示所有格时, 尤其是说中文时, 使用 `の` 代替 `的`.

## 如何编写 Git Commit Message

A changeset you commit should contain a description of the changes in its commit message.
Here is an example commit message (indented):

```
Deactivate shifted region

Do not silently extend a region that is not highlighted;
this can happen after a shift (Bug#19003).
* doc/emacs/mark.texi (Shift Selection): Document the change.
* lisp/window.el (handle-select-window):
* src/frame.c (Fhandle_switch_frame, Fselected_frame):
Deactivate the mark.
```

Here are guidelines for formatting them:

- Start with a single unindented summary line (commit log message line) explaining the change; don’t end this line with a period.
  If possible, try to keep the summary line to 50 characters or fewer; it must be shorter than 79 characters.

  Summary line starting with a semicolon and a space `; ` means it’s a small change.

- After the summary line, there should be an empty line.

- If the commit couldn’t be properly summarized in the brief summary line, you can put one or more paragraphs (after the empty line and before the individual ChangeLog entries) that further describe(s) the commit.

- Lines in ChangeLog entries should preferably be not longer than 63 characters, and must not exceed 78 characters.

- If only a single file is changed, the summary line can be the normal first line of a ChangeLog entry (starting with the asterisk).
  Then there will be no individual ChangeLog entries beyond the one in the summary line.

- If the commit adds new files, the file names must not begin with `-` and must consist of digits, English letters, and characters of the set `[-+./_]`.

- If the commit has more than one author, the commit message should contain separate lines to mention the other authors.
  The commit message for any contribution of LLM-generated content must include an “Assisted-by:” tag.
  E.g.,

  ```
  Co-authored-by: Alice Zuberg <alice@example.org>
  Assisted-by: Qwen 4 Max <kimi-agent-bot@users.noreply.github.com>
  ```

- Commit messages should contain only printable UTF-8 characters.

- Preferred form for several entries with the same content:

  ```
  * lisp/menu-bar.el (clipboard-yank, clipboard-kill-ring-save)
  (clipboard-kill-region):
  * lisp/eshell/esh-io.el (eshell-virtual-targets)
  (eshell-clipboard-append):
  Replace option gui-select-enable-clipboard with
  select-enable-clipboard; renamed October 2014.  (Bug#25145)
  ```

  (Rather than anything involving “ditto” and suchlike.)

  
