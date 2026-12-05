# math-solver-bot

![raycast-untitled](https://user-images.githubusercontent.com/29093946/207126560-251ef7c1-4b3c-43d0-8bd2-e628e9efa0c0.svg)

<p align="center">
   <a href="/LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg?style=flat" /></a>
</p>

A GitHub Actions workflow that replies to issue and pull request comments that are a math expression.

| Comment | Reply |
|---|---|
| `2 + 2` | `2+2` = **4** |
| `7/2` | `7/2` = **3.5** |
| `(1200 - 300) / 4` | `(1200-300)/4` = **225** |
| `2^10` | `2^10` = **1024** |
| `5/0` | `5/0` can't be calculated (check for division by zero or a typo). |
| `9^99999` | `9^99999` has 95424 digits, too long to post. |
| `+1`, `42`, `2026-12-05`, `12/05/2026`, `555-1234`, `looks good` | no reply |

## What it accepts

- Numbers with decimals, `+ - * /`, `^` for whole-number powers, and parentheses. Spaces are ignored.
- The whole comment has to be the expression, with at least one operator between two numbers. That way `+1`, a lone number, a date or a phone number like 555-1234 doesn't get a reply.
- Results have up to 10 decimal places.

## Usage

1. Copy [`.github/workflows/math-solver.yml`](.github/workflows/math-solver.yml) into your repo's `.github/workflows/` folder.
2. Comment a math expression on any issue or pull request. The bot replies a few seconds later.

It only needs permission to comment on issues and pull requests, and it doesn't check out your code. It doesn't reply to bots or to edited comments.

<img width="600" alt="The bot replying to a comment with the result" src="https://user-images.githubusercontent.com/29093946/207127409-a731bbec-37d5-43d8-ad1d-9e1845fbc233.png">

## License

MIT
