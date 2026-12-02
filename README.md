# Lab 16.1 — Full-Stack Integration Analysis

## What this is
A reading-and-viewing lab on how a React client and an Express server talk to each other: CORS, environment variables, and fetch vs axios.

## Files
- [reflection.md](reflection.md) — **graded reflection** answering the 3 questions (381 words)
- [reading-notes.md](reading-notes.md) — my notes from the articles and video

## Resources
- [Avoiding Cross-Origin Issues While Hosting Full Projects](https://dev.to/arunangshu_das/avoiding-cross-origin-issues-while-hosting-full-projects-1gi8) (dev.to)
- [The Ultimate Guide to Setting Up Your Dev Environment for CORS and Live APIs](https://www.wisp.blog/blog/the-ultimate-guide-to-setting-up-your-dev-environment-for-cors-and-live-apis) (wisp.blog)
- [React Proxy | Easiest Fix to CORS Error](https://youtu.be/N4yUiQiTvwU) (YouTube)

## What I learned / trip-ups
- A dev proxy only runs on my computer. Server-side CORS is the permanent fix.
- The **browser** asks for permission and the **server** gives it.
- `.env` (the file) goes in `.gitignore`. `process.env` is where the values show up in code.
- Run Git commands in Git Bash, not inside a file 😅