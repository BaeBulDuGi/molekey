# MoleKey 0.40.3 — Comment Snippets

[Download 0.40.3](https://github.com/BaeBulDuGi/molekey/releases/download/v0.40.3/MoleKey.vsix) · [한국어 사용법](comment-snippets.ko.md)

Type `//` on a blank line in Visual Studio and press **Tab**. Start typing a
section heading immediately. The `│` below shows where the caret lands.

```cpp
//--------------------------------------------------
// │
//--------------------------------------------------
```

MoleKey keeps the current indentation. Press **Ctrl+Z** once to undo the
expansion. A trailing comment such as `int n = 0; //` stays untouched.

## Choose from seven editable presets

The divider (`//`) is enabled by default. Add a dated task (`//todo`), a
FIXME reminder (`//fix`), a file header (`//file`), a function summary with
space for parameters and return values (`//func`), a note (`//note`) or a
change log entry (`//history`).

**Add missing presets** skips existing shortcuts, including disabled ones.
Adding an individual preset again creates a numbered copy such as `//todo2`.
Click **Apply** or **OK** to save your changes.

## Try a dated TODO

1. Open **Tools → Options → MoleKey → Comment Snippets**.
2. Choose **Add preset → //todo — Task** or select `//todo` if already added.
3. Check **Preview (sample)** and click **OK**.
4. Type `//todo` alone on a new line and press **Tab**. For example, on
   December 21, 2026, you get `// TODO (2026-12-21) │`.

## Make a file header

Choose the `//file` preset. Use **Expand editor** to edit
this template and **Insert variable** to customize it.

```cpp
// File         $filename$
// Created      $date$ $time$
// Description  $end$
```

The preview uses a sample file. Expansion uses the current file and local
time.

| Variable | Result |
| --- | --- |
| `$end$` | Caret position. Use once or omit to finish at the end. |
| `$date$` | Local date in yyyy-MM-dd format |
| `$time$` | Local time in HH:mm:ss format |
| `$filename$` | File name including extension |
| `$filepath$` | Full path, including local folders |
| `$$` | A literal dollar sign |

File variables expand to empty text when file information is unavailable.
Shortcuts are case-sensitive, unique and contain no whitespace. Place the
caret immediately after the shortcut with no text selected. You can disable
one template or turn off **Enable comment snippets** for all templates.
