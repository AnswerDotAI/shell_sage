# Release Notes

<!-- do not remove -->

## 1.1.11

### Bug Fixes

- Show the tool name and complete arguments before execution ([#111](https://github.com/AnswerDotAI/shell_sage/pull/111)), thanks to [@jph00](https://github.com/jph00)


## 1.1.10

### Bug Fixes

- Preserve capitalization in suggested commands and filenames ([#110](https://github.com/AnswerDotAI/shell_sage/pull/110)), thanks to [@jph00](https://github.com/jph00)


## 1.1.9

### Bug Fixes

- Stop repeating streamed replies after tool prompts ([#109](https://github.com/AnswerDotAI/shell_sage/pull/109)), thanks to [@jph00](https://github.com/jph00)


## 1.1.8

### Bug Fixes

- Honor the configured ShellSage mode ([#108](https://github.com/AnswerDotAI/shell_sage/pull/108)), thanks to [@jph00](https://github.com/jph00)


## 1.1.7

### Bug Fixes

- Remove the ignored AppleScript history pid ([#107](https://github.com/AnswerDotAI/shell_sage/pull/107)), thanks to [@jph00](https://github.com/jph00)


## 1.1.6

### New Features

- Support fastllm short model names via `resolve_model` and skip Rich Live output in raw mode ([#106](https://github.com/AnswerDotAI/`shell_sage`/issues/106))


## 1.1.5

### New Features

- Default to Anthropic Haiku, add `api_name` option for Responses API, expand env vars in config, pass `base_url`/`api_key` via `get_sage` ([#105](https://github.com/AnswerDotAI/`shell_sage`/issues/105))


## 1.1.4

### New Features

- new fd api ([#104](https://github.com/AnswerDotAI/shell_sage/issues/104))


## 1.1.3

### Bugs Squashed

- Send queries as explicit user Msg with Text part so piped context is never parsed as assistant tool or usage markers ([#102](https://github.com/AnswerDotAI/shell_sage/issues/102))
- Update CLI flags for fastcore.script hyphenation ([#101](https://github.com/AnswerDotAI/shell_sage/pull/101)), thanks to [@jph00](https://github.com/jph00)


## 1.1.2

- Update for new fastcore.script


## 1.1.0

### New Features

- Replace `vendor_name` option with vendor-prefixed model names ([#100](https://github.com/AnswerDotAI/`shell_sage`/pull/100)), thanks to [@ncoop57](https://github.com/ncoop57)
- Use fastllm StreamAccum for streaming response accumulation ([#96](https://github.com/AnswerDotAI/`shell_sage`/issues/96))
- Replace tmux C-l clear-history binding with shell-level `ssage_clear` script ([#92](https://github.com/AnswerDotAI/`shell_sage`/issues/92))


## 1.0.8

### New Features

- Add rgapi-backed rg/ls/fd tools and rename file operations to `file_view`/`file_create`/`file_str_replace`/`file_insert_line` ([#90](https://github.com/AnswerDotAI/`shell_sage`/issues/90))
- allow custom instructions ([#88](https://github.com/AnswerDotAI/`shell_sage`/pull/88)), thanks to [@RensDimmendaal](https://github.com/RensDimmendaal)


## 1.0.7

### New Features

- Fix: Print tool use details before permission check ([#81](https://github.com/AnswerDotAI/shell_sage/pull/81)), thanks to [@ncoop57](https://github.com/ncoop57)
- Use os.environ.get instead of subprocess to retrieve SHELL variable ([#80](https://github.com/AnswerDotAI/shell_sage/issues/80))


## 1.0.6

### New Features

- Add --raw flag to skip markdown rendering and print plain text output ([#78](https://github.com/AnswerDotAI/shell_sage/issues/78))


## 1.0.5


### Bugs Squashed

- Fix duplicated output during tool use by pausing Live display ([#76](https://github.com/AnswerDotAI/shell_sage/pull/76)), thanks to [@ncoop57](https://github.com/ncoop57)


## 1.0.4

### New Features

- Add optional `safecmd` ([#68](https://github.com/AnswerDotAI/shell_sage/issues/68))
- add bash keyboard shortcut to extract codefences ([#67](https://github.com/AnswerDotAI/shell_sage/pull/67)), thanks to [@RensDimmendaal](https://github.com/RensDimmendaal)
- Add `trust` ([#65](https://github.com/AnswerDotAI/shell_sage/issues/65))
- Optional reasoning; add `a` to always allow tool call ([#64](https://github.com/AnswerDotAI/shell_sage/issues/64))


### Bugs Squashed

- fix: EOFError when redirecting input and using tools ([#69](https://github.com/AnswerDotAI/shell_sage/pull/69)), thanks to [@ncoop57](https://github.com/ncoop57)


## 1.0.1

### New Features

- Show spinner, then stream, add ctrl+c support ([#63](https://github.com/AnswerDotAI/shell_sage/pull/63)), thanks to [@PiotrCzapla](https://github.com/PiotrCzapla)

### Bugs Squashed

- Fix macos terminal issues and teach ssage it name ([#57](https://github.com/AnswerDotAI/shell_sage/pull/57)), thanks to [@PiotrCzapla](https://github.com/PiotrCzapla)

## 1.0.0

### New Features

- Rewrite shell sage to use lisette ([#56](https://github.com/AnswerDotAI/shell_sage/pull/56)), thanks to [@ncoop57](https://github.com/ncoop57)
  - This PR is a major rewrite of shell sage to now use lisette which make it easier to use other llm providers. Additionally, we have done away with command and agent mode and having the default mode subsume these. Added additional tools and web search as well.


## 0.1.1

### New Features

- Deep Search on your own file system ([#42](https://github.com/AnswerDotAI/shell_sage/issues/42))
  - This feature would be akin to what many are calling deep search or deep research, in which an AI is given a bunch of tools where they can reason through and search for particular things either on the web or locally and then surface that information to the user in some sort of report or blob of information. However, for Shell Sage, this will be a new feature flag that will allow Shell Sage to create this tool loop for answering the particular user's question about their file system or set of files.

- Add RAG ([#25](https://github.com/AnswerDotAI/shell_sage/issues/25))



## 0.1.0

### New Features

- Add agent mode allowing shell sage to interact with your file system #43.

### Bugs Squashed

- Initial use after install errors looking for: fastlite ([#41](https://github.com/AnswerDotAI/shell_sage/issues/41))

## 0.0.9


### Bugs Squashed

- Initial use after install errors looking for: fastlite ([#41](https://github.com/AnswerDotAI/shell_sage/issues/41))


## 0.0.8

### New Features

- Add logging of queries and response to Sqlite #27 ([#32](https://github.com/AnswerDotAI/shell_sage/pull/32)), thanks to [@aditya0yadav](https://github.com/aditya0yadav)

### Bugs Squashed

- Fix: Handle invalid/empty tmux history-limit values ([#39](https://github.com/AnswerDotAI/shell_sage/pull/39)), thanks to [@nassersala](https://github.com/nassersala)
  - ### **Fix: Handle invalid/empty `tmux history-limit` values**  

## 0.0.7

### New Features

- Add version flag to cli ([#28](https://github.com/AnswerDotAI/shell_sage/issues/28))

### Bugs Squashed

- base_url error when user updates shell sage to new version with different config schema ([#22](https://github.com/AnswerDotAI/shell_sage/issues/22))

- command mode not working outside tmux session ([#21](https://github.com/AnswerDotAI/shell_sage/issues/21))

- tmux scrollback history does not check tmux session is active ([#20](https://github.com/AnswerDotAI/shell_sage/issues/20))


## 0.0.6

### New Features

- Make inserting commands in the command line frictionless ([#17](https://github.com/AnswerDotAI/shell_sage/issues/17))

- Add link to pygments for theme and lexer configuration ([#16](https://github.com/AnswerDotAI/shell_sage/issues/16))

- Add Support for OpenAI Compatible Providers ([#12](https://github.com/AnswerDotAI/shell_sage/issues/12))

### Bugs Squashed

- Having inline comments in config causes errors ([#18](https://github.com/AnswerDotAI/shell_sage/issues/18))

- TypeError: option values must be strings when starting with fresh config ([#15](https://github.com/AnswerDotAI/shell_sage/issues/15))


## 0.0.5


### Bugs Squashed

- ShellSage Not Seeing Full Tmux History ([#11](https://github.com/AnswerDotAI/shell_sage/issues/11))

### Features Added

- Add configuration through ~/.config/shell_sage/shell_sage.conf file
- Default history length to tmux's scrollback history 
- Add system info to prompt

## 0.0.4

- Add support for OpenAI models
- Remove action mode
- Add ability to configure shell sage with a configuration file


## 0.0.3
