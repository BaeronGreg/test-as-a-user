# Test as a user

A skill for [Claude Code](https://claude.com/claude-code) that tests a program the way an ordinary person uses it. It hunts for data loss first, looks at every window with its own eyes, proves each finding, and says honestly what it has not checked.

![Three files before, and the same folder after an undo: the program said "Undone", but the old 2.txt is gone](images/before-after.svg)

It is plain text: no code, no dependencies, nothing to run.

**[English](skills/test-as-a-user/SKILL.md)** · **[Українською](skills/testuvannia-ochyma-korystuvacha/SKILL.md)**

## Where the rules come from

They were written down while testing [Teka](https://github.com/BaeronGreg/teka), a file manager for Windows, before its releases. The tester made 128 numbered findings. Seven of them were ways to lose a file or a folder, while more than 300 automatic tests were passing. Some of the seven:

| What a person did | What was lost |
|---|---|
| Replaced a file in use, closed the other program, pressed “Retry” | the old file |
| Extracted an archive over existing files | the old files |
| Pressed “Copy anyway” on a drive without enough space, then “Replace” | the old files |
| Copied a file where a folder of the same name stood, it failed, then Ctrl+Z | that folder went to the Recycle Bin |
| Searched for duplicates, edited one of the files, then deleted the duplicates | the edited file |

The skill also keeps the tester's own mistakes: testing the old build, a script that clicked beside the button, a “sparse” file that filled the drive.

## What it does

- **No harm.** It works only in its own test folder, never fills the drive, and closes everything behind itself.
- **Data loss first.** Every button of every question, undo after every action, files in use, stops in the middle, other drives, lists that have gone stale.
- **Its own eyes.** It opens the screenshots of small windows, other themes and languages, and does not trust a script alone.
- **Proof.** The files are compared before the action, after it, and after the undo. A new check has to fail once where the bug surely exists.
- **An honest verdict.** One line on top, and right beside it the places that are still unchecked.
- **It knows when to stop.** One round for a version, a second one only for data loss, a crash or a broken main action. Minor things go on a list.

## Install

1. Copy the folder of the language you want, `skills/test-as-a-user` or `skills/testuvannia-ochyma-korystuvacha`, into `~/.claude/skills/` (on Windows, `%USERPROFILE%\.claude\skills\`).
2. Open a new session.
3. Ask, for example: *“Test this build as an ordinary user before the release.”*

Read the file before you install it, as you should with any skill.

It works best in a session of its own, apart from the one that writes the code: the tester then judges the program and not the intentions behind it. A third session that only reads the changes is worth having too: in Teka it found four ways to lose files that the tester and the automatic tests had missed. Give it a folder with test files and a way to click and take screenshots.

## Українською

Скіл для Claude Code, який перевіряє програму так, як нею користується звичайна людина: спершу шукає втрату даних, дивиться на кожне вікно очима, доводить знахідки й чесно каже, чого не перевірив. Це лише текст, без коду.

Правила записано під час перевірки файлового менеджера [Teka](https://github.com/BaeronGreg/teka). На картинці справжня знахідка: програма написала «Скасовано», а старого файлу вже не було ні в теці, ні в Кошику. Траплялося це лише після кнопки «Повторити».

Щоб встановити, скопіюйте теку `skills/testuvannia-ochyma-korystuvacha` у `%USERPROFILE%\.claude\skills\` і відкрийте новий чат. Найкраще працює в окремому чаті, не в тому, де пишеться код.

## License

[MIT](LICENSE)
