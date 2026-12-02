# Marc-Corey Faustin | Projects

So this is where I show what I've built. Some of the code is public and linked below. The rest is private, but here is what each project does and where you can see it live.

I'm a junior full-stack developer working toward quantitative development.

- **Portfolio site:** https://marc-corey-portfolio.vercel.app

## Code you can read

### sec-earnings-times

Python library that gives free historical earnings release times from SEC filings, plus the first trading day that could react to each one. I tested it on 1,571 earnings releases from 200 companies. It matched Yahoo Finance's reaction day on 1,560 of them (99.3%). When the two disagreed and I checked the press releases, Yahoo was wrong 6 times and the SEC data 2 times.

- **Stack:** Python, pandas, SEC EDGAR
- **Code:** https://github.com/marc-corey-faustin/sec-earnings-times

### FieldTrack

REST API for field service work orders. A dispatcher creates a job, assigns a technician, and moves the job through its steps until it's done. 35 automated tests run on every push.

- **Stack:** C#, ASP.NET Core, EF Core, SQL Server, xUnit
- **Code:** https://github.com/marc-corey-faustin/FieldTrack

## Open-source pull requests

Fixes I've sent to finance libraries other people use. Each link shows where it stands.

- **backtesting.py** [#1451](https://github.com/kernc/backtesting.py/pull/1451): adds an optional expiry to limit and stop orders, because right now an order that never fills stays open forever.
- **yfinance** [#3059](https://github.com/ranaroussi/yfinance/pull/3059): tells users what to install when price repair is missing the packages it needs.
- **yfinance** [#3062](https://github.com/ranaroussi/yfinance/pull/3062): when Yahoo sends a blank daily bar, rebuilds it from regular trading hours only, not pre-market and after-hours.

## Other projects

### Two Second Sites

My website business. I build fast, phone-first websites for small businesses in Howard County, Maryland. Every site gets its own design, no templates.

- **Live:** https://twosecondsites.com

### Peezy's Picks Discord Bot

Discord bot for a live sports picks community. It reads the screenshots members post, turns them into structured data, and keeps a public records board that grades every pick. Every update has to pass over 500 automated tests before it ships.

- **Stack:** Python

### Vendor Risk (VeriPay Control)

Workflow tool for reviewing vendor payment change requests before money moves. It covers intake, explainable risk scoring, verification evidence, approval routing, and audit export.

- **Stack:** Python, FastAPI, React
- **Live:** https://veripay-control.vercel.app

### Email Outreach Assistant

Tool that connects to Gmail, screens businesses against set criteria, and drafts follow-up emails on a schedule. I use it for outreach for Two Second Sites.

- **Stack:** Python, Gmail API

### Website demo samples

Six fictional website demos that show what I build for clients, from a one-page personal site to a small business site with a backend booking add-on.

- **Stack:** HTML, CSS, JavaScript
- **Live:** https://fictional-portfolio-demo-hub.vercel.app

### Riftbound Arena

Roblox combat game MVP with server-authoritative sword combat, four abilities, a tutorial, training enemies, and a boss fight.

- **Stack:** Lua, Roblox Studio

### Pylot

Interactive Python learning platform with lessons and saved progress.

- **Stack:** Python, Streamlit, SQLite

### Website Client Finder

Web app for finding potential website clients.

- **Stack:** TypeScript, vinext, Drizzle

## Want to see more code?

If a project's code isn't public, just ask. You can reach me on [LinkedIn](https://www.linkedin.com/in/marc-corey-faustin/).

---

Copyright (c) 2026 Marc-Corey Faustin. All rights reserved. Nothing here may be copied, reused, or redistributed without written permission, except where a project has its own license (sec-earnings-times is MIT).
