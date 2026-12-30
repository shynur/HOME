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
