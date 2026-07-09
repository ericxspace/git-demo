# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A collection of front-end learning exercises (in Vietnamese) covering HTML, CSS, and vanilla JavaScript. There is no application entry point — each folder is an independent, self-contained exercise.

## Development

- There is **no build system, package manager, linter, or test suite**. Everything is plain static HTML/CSS/JS with no dependencies.
- To run any exercise, open its `.html` file directly in a browser (or serve the folder with `python3 -m http.server` if needed, e.g. for the canvas game in `CASE STUDY/` which loads local images).
- Each exercise pairs an `.html` file with a same-named `.js` (and sometimes `.css`) file in the same folder, referenced by relative path.

## Structure and conventions

- Top-level folders group exercises either by date (`25-3/`, `28-03/`, `04-04/`, `05-04/`, `06-04/`, `08-04/`) or by topic (`BAI TAP/`, `CASE STUDY/`, `bai tap tao form co ban/`, etc.).
- Folder and file names are Vietnamese, frequently contain **spaces, brackets, and trailing spaces** (e.g. `[bt] tao may tinh/`, `bai tap tao CV ca nhan /`). Always quote paths in shell commands.
- Naming prefixes: `[bt]` = bài tập (exercise/homework), `[th]` / `[thuc hanh]` = thực hành (practice).
- Code style is beginner vanilla JavaScript: global `let` variables, DOM access via `document.getElementById`, inline `onclick` handlers in HTML, UI rebuilt by assigning template-literal strings to `innerHTML`. Identifiers and comments are typically Vietnamese (`hienthi`, `hanghoa`, `maytinh`). Match this style when editing existing exercises — do not introduce modules, frameworks, or build tooling.
- `CASE STUDY/` is the largest piece: a Flappy-Bird-style canvas game (`index.html` + `main.js` + PNG assets loaded by relative path).

## Git

- Commit messages are short and informal (historically `baitap`, `bai tap`, `up bai`).
- The default branch is `master`.
