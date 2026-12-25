# Test as a user

A skill for [Claude Code](https://claude.com/claude-code) that tests a program the way an ordinary person uses it: it hunts for data loss first, looks at every window with its own eyes, proves each finding, and says honestly what it has not checked.

It is plain text: no code, no dependencies, nothing to run. The rules come from testing a real Windows file manager before a release, where this way of working found several ways to lose a file that hundreds of automatic tests had missed.

- **English** — [skills/test-as-a-user/SKILL.md](skills/test-as-a-user/SKILL.md)
- **Українською** — [skills/testuvannia-ochyma-korystuvacha/SKILL.md](skills/testuvannia-ochyma-korystuvacha/SKILL.md)

## What is in it

- **Do no harm**: only its own test folder, never fill the drive, close everything behind itself.
- **Data loss first**: every button of every question, undo after every action, files in use, stops in the middle, other drives.
- **Look with your eyes**: screenshots of small windows, all themes and languages.
- **Prove it**: the state before, after and after the undo; a control experiment; a check that has failed at least once.
- **An honest verdict**: one line on top, and right beside it what has not been checked.

## Install

Copy the folder of the language you want into `~/.claude/skills/` (on Windows, `%USERPROFILE%\.claude\skills\`), and open a new session. Then ask, for example: *“Test this build as an ordinary user before the release.”*

Read the file before you install it, as you should with any skill.

## Українською

Скіл для Claude Code, який перевіряє програму так, як нею користується звичайна людина: спершу шукає втрату даних, дивиться на кожне вікно очима, доводить знахідки й чесно каже, чого не перевірив. Це лише текст, без коду. Щоб встановити, скопіюйте теку `skills/testuvannia-ochyma-korystuvacha` у `%USERPROFILE%\.claude\skills\` і відкрийте новий чат.

## License

[MIT](LICENSE)
