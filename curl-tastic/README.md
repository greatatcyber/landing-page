# CurlTastic

CurlTastic is a single-page browser app for building `curl` commands to test HTTP (HyperText Transfer Protocol) APIs (Application Programming Interfaces). Fill in the destination, headers, authentication and body, and it writes a command you can copy and paste into a terminal. Each part of the command is explained in plain English underneath it.

It is styled to match the [Great@Cyber](https://greatatcyber.uk) tools.

## Getting started

Open `CurlTastic.html` in any modern web browser. There is nothing to install and no server to run. The whole app, including the logo, is in that one file, and it works offline.

CurlTastic only **writes** the command. It never sends a request itself; you run the command in your own terminal.

## Features

### Request

- **Method:** GET (the default), POST, PUT, PATCH, DELETE, HEAD or OPTIONS.
- **Destination URL:** the box shows `https://api.example.com/v1/orders` as a grey hint until you click into it.
- **Query parameters (Params tab):** name–value rows that are URL-encoded and added after `?`. Untick a row to leave it out without deleting it.

### Headers

- Add, edit, untick or remove headers.
- One-tap buttons for common headers: `Content-Type`, `Accept`, `User-Agent`, `Cache-Control`, `X-Request-ID` (generates a new ID), `Accept-Language`, `Cookie`, `If-None-Match` and `Origin`.
- Header names auto-complete from a list of common ones.

### Authentication (Auth tab)

- **Bearer token:** sent as `Authorization: Bearer <token>`.
- **Basic:** username and password, sent with `-u`. Leave the password blank and curl asks for it when the command runs, which keeps it out of your shell history.
- **API key:** sent in a header (for example `X-API-Key`) or as a query parameter.
- **Environment variable option:** the command refers to a variable such as `$API_TOKEN` instead of containing the secret. The page shows how to set the variable in your chosen terminal.

### Body

| Body type | What CurlTastic writes | Notes |
|---|---|---|
| None | nothing | Usual for GET and DELETE |
| JSON | `--data-raw '…'` | Checks the JSON (JavaScript Object Notation) as you type, has a Format button, can minify it in the command, and adds `Content-Type: application/json` unless you set your own |
| Form | `--data-urlencode 'name=value'` per field | Sent as `application/x-www-form-urlencoded` |
| Multipart | `-F 'name=@path'` for files, `--form-string 'name=value'` for text | For file uploads (`multipart/form-data`) |
| Raw text | `--data-raw '…'` | You choose the content type |
| From file | `--data-binary @path` | Sends the file unchanged |

CurlTastic does not use plain `-d`. With `-d`, a value starting with `@` is read as a file name, and files read with `-d` lose their line breaks. `--data-raw` and `--data-binary` avoid both problems.

When the method is POST and there is a body, `-X POST` is left out because curl already uses POST for a body. Other methods with a body get `-X`.

### Options

Tickboxes for common curl flags, each with a short explanation:

| Option | Flag |
|---|---|
| Follow redirects | `-L` |
| Show response headers | `-i` |
| Verbose | `-v` |
| Silent | `-s` |
| Show errors | `-S` |
| Compressed | `--compressed` |
| Fail on errors | `-f` |
| Skip certificate checks | `-k` |
| Overall time limit | `-m` |
| Connection time limit | `--connect-timeout` |

An **Extra arguments** box adds anything else to the end of the command exactly as typed.

### Output

- **Terminal:** macOS / Linux, Windows cmd or PowerShell. Quoting follows each terminal's rules. PowerShell commands use `curl.exe`, because plain `curl` in Windows PowerShell 5.1 is a different command.
- **One option per line:** splits the command across lines with the right continuation character (`\`, `^` or `` ` ``).
- **Long flag names:** for example `--header` instead of `-H`.
- **Pipe options (macOS / Linux only):**
  - **JSON prettify:** adds `| jq .` to indent the response. Needs jq (`brew install jq` on macOS, `sudo apt install jq` on Debian or Ubuntu).
  - **Pipe to `less`:** adds `| less` so you can scroll through long output.
  - **Send errors to `less` too:** adds `2>&1` so error messages and Verbose output reach `less`. When combined with JSON prettify, curl and jq are grouped in brackets so those messages skip the JSON formatter:

    ```
    ( curl \
      https://api.example.com/v1/orders \
      | jq . ) 2>&1 \
      | less
    ```

- **Copy button:** or press Ctrl + Enter (⌘ + Enter on a Mac).
- **What each part does:** a plain-English line for every part of the command.
- **Warnings:** for example a missing URL, invalid JSON, a secret shown in plain text, certificate checks turned off, `-i` used with JSON prettify, or quoting problems in Windows terminals.

### Import

**Import curl** reads an existing command, such as one copied from your browser's developer tools ("Copy as cURL") or from API documentation, and fills in the form. Data sent with `-d` is sorted into the right Body type: JSON, Form, From file or Raw text. Flags it does not recognise go into Extra arguments.

### Saved requests, undo and new request

- **Saved requests:** name and save the current request, then load or delete it later.
- **Undo:** steps back through your changes (also Ctrl + Z or ⌘ + Z when you are not typing in a box).
- **New request:** clears everything back to the empty defaults.

## Data and privacy

- Nothing is sent anywhere. All data stays in your browser's local storage on this device.
- The current request and your saved requests are remembered between visits.
- Tokens, passwords and API keys are **not** stored unless you tick "Remember tokens and passwords on this device".

Local storage keys used:

| Key | Holds |
|---|---|
| `ct.cur` | The request you are working on |
| `cb.saved` | Saved requests |
| `cb.remember` | Whether secrets are remembered |
| `cb.tab` | The last tab you had open |

## Limitations

- CurlTastic does not run the request or show the response.
- The importer handles the common curl flags; anything unusual goes into Extra arguments for you to check.
- Windows terminals cannot hold line breaks inside a value, so use "Minify in the command" for JSON or send the body from a file. Windows PowerShell 5.1 strips double quotes from values passed to `curl.exe`; PowerShell 7.3 or later does not.
- Requires a modern browser (recent Chrome, Edge, Safari or Firefox).

## Please read before use

- CurlTastic was built with AI (artificial intelligence) assistance and has not been formally security tested.
- Read a command before you run it, especially one you imported from somewhere else.

## Files

| File | Purpose |
|---|---|
| `CurlTastic.html` | The complete app: HTML, CSS and JavaScript in one file |
| `README.md` | This document |
