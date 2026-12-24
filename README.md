<div align="center">

<img src="assets/Logzilla.png" width="120" alt="Logzilla logo">

# Logzilla

A log viewer for Windows that can open very large files.

**[Download the latest version](https://github.com/RayonN23/Logzilla/releases/latest)** · [Report a bug or suggest a feature](https://github.com/RayonN23/Logzilla/issues)

</div>

![Logzilla with a web server log open. A chart along the top shows how many entries were logged over time, with a burst of errors in red.](assets/screenshot.png)

Logzilla opens logs that are too big for Notepad. You can search and filter them,
merge several onto one timeline, and read JSON logs as normal text.

It is free, and it works on your own computer. Log contents are only sent anywhere if you
turn on the AI assistant and ask it a question.

## Install

Download `Logzilla-Setup.exe` from the
[latest release](https://github.com/RayonN23/Logzilla/releases/latest) and run it.
You don't need administrator rights or anything else installed.

To open `.log` files with a double-click, right-click one and choose **Open with › Choose
another app › Logzilla**, then tick **Always use this app**.

Logzilla checks for a new version once a day and shows a button in the title bar when
there is one. It only installs it if you choose **Update now**.

## What it does

- **Opens big files.** A 1 GB log takes about nine seconds, and you can keep typing while it searches.
- **Searches whole entries.** A word deep in a stack trace finds the error it belongs to. You can use phrases, exclusions and regular expressions.
- **Filters** by severity, by time, or by any field in the log, such as a request ID or status code.
- **Merges up to 12 logs** in time order, even if they use different date formats or time zones.
- **Reads JSON logs** from Serilog, pino, Bunyan and Elastic, and any other log with one JSON object per line. Fields can be shown as columns.
- **Shows times** as written in the log, in your local time, or in UTC.
- **Groups similar messages**, so you can see which ones fill the log and which are rare.
- **Keeps bookmarks and notes** for the next time you open the log, and exports them as a timeline.
- **Exports what you filtered**, as it was, as plain text, or with personal data hidden.
- **Opens logs inside a `.zip`** and follows a log while it is still being written.
- **Answers questions about the log** with GitHub Copilot, Claude or OpenAI, if you turn that on.

## Searching

| Type this | To find |
|---|---|
| `timeout retry` | Entries with both words |
| `"connection reset"` | That exact phrase |
| `timeout -heartbeat` | Entries with `timeout` but without `heartbeat` |

The `.*` button turns on regular expressions, and `Aa` matches upper and lower case.
**Filter to matches** hides everything else. **Highlight** keeps every entry and marks the matches.

To filter on a field, press **+ Field filter** and pick from the fields and values in the log.
To filter by time, drag across the chart, or press **Time** and type a range such as `20:00 - 21:00`.

## Shortcuts

| Keys | What they do |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>O</kbd> | Open files |
| <kbd>Ctrl</kbd>+<kbd>M</kbd> | Merge the open files |
| <kbd>Ctrl</kbd>+<kbd>F</kbd> | Search |
| <kbd>Enter</kbd> / <kbd>Shift</kbd>+<kbd>Enter</kbd> | Next / previous match |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd> | Add a field filter |
| <kbd>E</kbd> / <kbd>Shift</kbd>+<kbd>E</kbd> | Next / previous error |
| <kbd>W</kbd> | Show only warnings and errors |
| <kbd>M</kbd> / <kbd>N</kbd> | Bookmark an entry / write a note on it |
| <kbd>Ctrl</kbd>+<kbd>E</kbd> | Export the entries shown |
| <kbd>Ctrl</kbd>+<kbd>R</kbd> | Reset all filters |
| <kbd>F6</kbd> | Follow the file as it grows |

Press <kbd>F1</kbd> in Logzilla for the full list.

## AI assistant

The assistant is off until you set it up under **AI settings** in the menu. You need a GitHub
Copilot subscription, or an API key for Claude or OpenAI. Copilot also needs the
[GitHub Copilot CLI](https://docs.github.com/copilot), version 1.0.113 or later, which
Logzilla can install for you.

Then open the **AI Chat** tab and ask something like *"What went wrong around 08:14?"*
Answers give line numbers you can click to check them.

- It sends the parts of the log needed for your question, never the whole file.
- Email and IPv4 addresses, GUIDs, passwords, keys and tokens are replaced with placeholders before
  anything is sent, unless you turn that off. It can't recognise IPv6 addresses, phone numbers, or
  the names of people and computers.
- It can only read the open log. It can't change files, run programs or browse the web.
- **What was sent**, in the tab's **•••** menu, shows exactly what left your computer.

## Good to know

- JSON logs need one object per line. Other JSON is shown as plain text.
- Live tail works on one file at a time, so it can't follow a merged view.
- If a log doesn't say which time zone it uses, Logzilla asks you.
- Settings and bookmarks are kept in `%APPDATA%\Logzilla`.

<details>
<summary><b>For administrators</b></summary>

### Setup options

| Command | What it does |
|---|---|
| `Logzilla-Setup.exe /silent` | Install without a window |
| `Logzilla-Setup.exe /dir=D:\Tools\Logzilla` | Install in another folder |
| `Logzilla-Setup.exe /uninstall` | Remove Logzilla. Add `/silent` to skip the question |

The exit code is 0 if it worked and 1 if it failed or was cancelled. Scripts should use
`start /wait` to wait for it to finish. The default folder is `%LOCALAPPDATA%\Programs\Logzilla`.

### Policies

Set these under `HKLM\SOFTWARE\Policies\Logzilla`, with Group Policy or Intune for example.
Users can't override them.

| Value | Type | Effect |
|---|---|---|
| `UpdatesDisabled` | DWORD `1` | Turns off updating |
| `AIDisabled` | DWORD `1` | Turns off the AI assistant |
| `AIAllowedProviders` | String | Allows only these providers, e.g. `copilot,anthropic` |
| `AIRequireRedaction` | DWORD `1` | Always hides personal data |
| `AIRequireRecord` | DWORD `1` | Always keeps a record of what was sent, in `%APPDATA%\Logzilla\ai-record` |
| `AIAnthropicEndpoint` | String | The only Claude address that can be used |
| `AIOpenAIEndpoint` | String | The only OpenAI address that can be used, e.g. Azure OpenAI |
| `AIGitHubClientId` | String | Your organisation's own GitHub app for **Sign in with GitHub** |

</details>

## License

Logzilla is free to use under the terms in [LICENSE](LICENSE). The source code is not public.
Versions 3.2.0 and earlier were released under the MIT License. Bundled components are listed in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
