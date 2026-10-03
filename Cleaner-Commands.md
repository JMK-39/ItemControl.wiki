**English** | [简体中文](清理命令)

# Cleaner commands

| Command | Purpose / access |
| --- | --- |
| `/kt clean help` | Show cleaner commands |
| `/kt clean bin [index]` | Open trash history; index 1 is newest |
| `/del bin [index]` | Alternative trash-bin command |
| `/kt del bin [index]` | The same alias under `/kt` |
| `/kt clean trash` | Delete all stored trash history; level 2 |
| `/kt clean auto <true/false>` | Enable/disable the automatic schedule; level 2 |
| `/kt clean toggle <true/false>` | Enable/disable the cleaner as a whole; level 2 |
| `/kt reload` | Reload registered configuration and reset the cleaner timer; level 2 |

`/kt clean toggle false` also prevents manual cleaning. `/kt clean auto false` only turns off the automatic schedule.
