# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a GitHub profile README repository. The README.md file is displayed on the GitHub profile page at github.com/raul-gracia.

## Structure

- **README.md** - Profile content with bio, tech stack badges, social links, and GitHub stats
- **.github/workflows/main.yml** - GitHub Actions workflow that fetches latest blog posts from Medium (runs daily at midnight)

## Working with This Repository

No build commands, tests, or dependencies exist. Changes are made directly to README.md using Markdown and shield.io badges.

The blog post workflow uses `gautamkrishnar/blog-post-workflow` to auto-update the README with posts from the Medium feed at `https://medium.com/digital-rain`.
