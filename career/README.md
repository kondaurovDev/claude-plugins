# Career for Claude

A Claude plugin for [Career](https://career.kondaurov.dev), an app that keeps your work
history as a library of facts and writes your resumes from it for the vacancies you save.
With the plugin you do the talking part in Claude:

- **Fill your profile.** Claude puts the app's questions to you and saves each thing you
  did, in your own words, as a fact the app words for your resumes.
- **See your vacancies.** Which you saved, how your profile covers one, what it lacks.
- **Have a post written for LinkedIn.** Claude writes it from your words or your article,
  by the app's rules and your own, keeps it in Career as Markdown on your yes and gives
  you the text ready for the feed — bold kept, blank lines kept. You publish it.
- **Have a resume written for a vacancy.** Claude writes it from your facts only, by the
  app's rules and your own, prints it as the app prints, checks every line against its
  fact, shows you the pages, and saves it under the vacancy on your yes. Ask for a second
  check, and a reviewer that did not write it reads it too.

- **Have your saved vacancies read again.** Claude reads each posting by the app's rules of
  today and saves the reading under its vacancy; the app keeps only the lines that stand in
  the posting's own text.

The app keeps every wording, check and rule: the plugin is the connector to it, five
short skills, the reviewer and the reader. What Claude writes a resume or a post by comes from the app each
time, so it changes without a new version of the plugin.

## Install

You need a Career account and a key: in the app, Settings → Claude → «Создать ключ».

**Claude Code**

```sh
claude plugin marketplace add kondaurovDev/claude-plugins
claude plugin install career@kondaurov
```

The key is asked for when the plugin is enabled; `claude plugin configure career` takes it
again.

**claude.ai** (the web, the desktop and the phone): Customize → Plugins → Add → Add
marketplace, `kondaurovDev/claude-plugins`, then turn on «Sync automatically» and add
Career. The key goes in when it is asked for, or in the plugin's Connectors tab as the
`x-api-key` header.

## What is inside

| Path                         | What                                                                   |
| ---------------------------- | ---------------------------------------------------------------------- |
| `.claude-plugin/plugin.json` | The manifest; `userConfig.api_key` is your key                         |
| `.mcp.json`                  | Career's connector, the key sent as `x-api-key`                        |
| `skills/profile/`            | Filling the profile in a conversation                                  |
| `skills/vacancies/`          | The saved vacancies, one against the profile                           |
| `skills/resume/`             | A resume for one vacancy: sends to the app for the rules and the steps |
| `skills/post/`               | A post for a feed: sends to the app for the rules and the steps        |
| `skills/reread/`             | Saved vacancies read again: three shown first, the rest by readers     |
| `agents/resume-reviewer.md`  | A second check of that resume, when you ask for one                    |
| `agents/posting-reader.md`   | Reads a few saved vacancies again, each in a window of its own         |

The reviewer and the reader run in Claude Code and in Cowork; chat on the web and on the
phone has no agents, and there a second check is the writer's own and it says so, and
vacancies are read again a few in a conversation.
