# PM Insights Claude Code Setup Guide

A step-by-step setup guide that gets product managers ready to build with Claude Code, GitHub and Vercel in about 20 minutes.

**Live guide:** https://claude-code-setup-tutorial.vercel.app

Also on GitHub Pages: https://rahulshaw-pm.github.io/ClaudeCodeSetupTutorial/

[![PM Insights Claude Code setup guide](screenshot.png)](https://claude-code-setup-tutorial.vercel.app)

## What it covers

**Claude Code**
1. Install Claude Code (Homebrew or the direct installer on Mac; winget or PowerShell on Windows)
2. Check it runs and fix your PATH if needed
3. Sign in with your Claude account
4. Run your first prompt

**GitHub**

5. Create a GitHub account
6. Install Git and the GitHub CLI
7. Sign in with `gh auth login`
8. Ask Claude Code to check your setup

**Vercel**

9. Create a free Hobby account with "Continue with GitHub"

## Features

- Mac and Windows instructions, switchable at the top
- One-click Copy on every command and prompt
- Tick off steps as you go, with a progress ring; progress is saved in your browser
- Works on desktop and mobile, in light and dark mode

## Stuck?

Run `claude doctor` in your terminal, or see the official docs at [code.claude.com/docs/en/setup](https://code.claude.com/docs/en/setup).

## Run it locally

It's a single `index.html` with no build step. Open it in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## About

Made by Rahul Shaw for [PM Insights](https://www.linkedin.com/newsletters/pm-insights-7531437172420304896/), a weekly newsletter on AI, tech and product decisions.
