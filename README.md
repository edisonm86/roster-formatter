# Roster formatter

A single-page tool that turns one student roster into the separate upload files that different platforms ask for.

> **This is not the code used at work.** I made a tool like this for my job, to get learner reports ready for upload to our learning and chat platforms. This public version was rewritten to keep internal processes private. The column names, rules, and file layouts are generic, and the sample students are fictional.

## Try it

[Open the live version](https://edisonm86.github.io/roster-formatter/) and choose **Try it with sample data**. You can also download `index.html` and open it in a browser.

## What it does

1. Reads a roster CSV and checks that the expected columns are there.
2. Skips students who already have an account, aren't active, have no email address, or appear twice, and lists the reason for each.
3. Creates one CSV each for a course platform, a team chat, and a learning management system.

## Handling student data

- **It stays on the computer.** The page makes no network requests and saves nothing.
- **Formula injection:** a spreadsheet can run a cell that starts with `=`, `+`, `-`, or `@`. The tool adds an apostrophe so the cell is treated as text.
- **Script injection:** roster values are added to the page as text, never as HTML.

## Adapting it

The settings at the top of the script hold the required columns, the active status, and the columns for each output file.

---

Edison Maniwang · [LinkedIn](https://www.linkedin.com/in/edisonmaniwang)
