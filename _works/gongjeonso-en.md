---
layout: works-single
title: Gongjeonso (public IT career hub)
lang: en
order: 1
permalink: /en/works/gongjeonso
category: Ongoing Projects
category_slug: on-going-projects
image: assets/img/works/gongjeonso/gongjeonso-thumb.png
short_description: A static site that fills itself every night with public-sector IT job postings, news issues, and interview questions

full_image: assets/img/works/gongjeonso/gongjeonso-thumb.png
gallery:
  - assets/img/works/gongjeonso/gongjeonso-db.png
  - assets/img/works/gongjeonso/gongjeonso-issue.png
info:
  - label: Period
    value: 2026.11 ~ running (solo)
  - label: Frontend
    value: HTML, CSS, vanilla JS (no framework, no external CDN)
  - label: Build
    value: Python static generator, 8,200 lines; verification script, 2,471 lines
  - label: Infra
    value: GitHub Actions, Vercel, Supabase (Postgres), Google Analytics 4
  - label: Data
    value: 5 JSON files (jobs, issues, tech Q&A, behavioral questions, agency DB)

description1:
  show: yes
  title: Overview
  text1: >
    I built this site while preparing for IT roles at Korean public institutions, because job postings and interview prep were always in different places. Open postings, the day's public-sector IT news, technical and behavioral interview questions, and each agency's hiring requirements sit in four tabs on one page.
    <br/><br/>
    I did the planning, data collection, front end, deployment, and operations alone. It runs as static files with no server, and new postings and issues land every night at midnight.
    <br/><br/>
    <a href="https://gongjeonso.vercel.app/" target="_blank">🌐 gongjeonso.vercel.app</a>
  text2: >
    <strong>Design</strong><br/>
    Cream (#FAF8F4) base with terracotta (#B4552F) accents and plenty of whitespace. Diagrams are generated as SVG at build time, so the first screen renders without a single image file, and the seven themes (default, dark, spring, summer, autumn, christmas) only swap color tokens.
    <br/><br/>
    <strong>Scale</strong><br/>
    8,200 lines in the build script, 2,471 in the verification script, 14 browser check scripts. 84 technical interview questions, 26 behavioral questions, 66 agencies, and up to 15 issues added per day.

description2:
  show: yes
  title: Key Features
  text1: >
    <strong>Job postings</strong><br/>
    Pulls IT postings from the public ALIO open API every night, drops expired ones, recalculates D-day, and filters by agency, employment type, location, and deadline. Saved conditions (entry level, employment type, region, whether a certificate is required, stack of interest) narrow the list on the next visit too.
    <br/><br/>
    <strong>IT issues</strong><br/>
    Up to 15 public-sector IT and security articles per day, chosen so the last 7 days do not repeat. Each issue gets an explanation that runs background, problem, conclusion, a PT whiteboard (diagram, three key points, one-line takeaway), and model answers for PT, technical, and behavioral questions. The last 30 days stay browsable by date.
  text2: >
    <strong>Technical interview, 84 questions</strong><br/>
    Ten fields (DB, security, network, Java/Spring, failure and DR, and more). Each card holds a conclusion-first answer in three lines, term definitions, three follow-up questions with model answers. Three new questions are added daily after the hand-written set.
    <br/><br/>
    <strong>Behavioral interview, 26 questions</strong><br/>
    Five categories: public ethics, conflict and collaboration, problem solving and failure, motivation, security awareness. Answers are structured to state the conclusion first.
    <br/><br/>
    <strong>Agency DB, 66 public institutions</strong><br/>
    Certificate requirements, written test or coding test format, and interview stages per agency, with a three-row filter to narrow them down. Agencies currently accepting applications get a badge that leads to the posting. Values that the original posting does not state are left blank rather than filled in.

description3:
  title: Design Decisions
  githubgist_url: https://gongjeonso.vercel.app/
  text1: 🌐 gongjeonso.vercel.app
  text2: >
    <strong>No server</strong><br/>
    The data is five JSON files, and the build script renders them into HTML. The nightly job commits both the JSON and the HTML, and Vercel deploys it. For one person, a server and a database add billing and failure points, so only the two numbers that need persistence, likes and visits, live in Supabase, where direct writes are denied and two RPCs are the only way to change a value.
    <br/><br/>
    <strong>Generated content has to pass checks before it ships</strong><br/>
    Publishing whatever an outside AI returns turns a wrong value into a live page. The response schema is fixed, issues that repeat the last 7 days and questions that duplicate existing ones are rejected, and when a response still fails validation the previous data stays. The build check (verify.py) covers tags, color contrast, SVG coordinates, leaked personal data, and the actual rendered width of titles and summaries. Any failure stops the commit, so the previous page remains live.
    <br/><br/>
    <strong>First load went from 11.8MB to 0.8MB</strong><br/>
    One whiteboard illustration was base64-copied into 126 issue detail views, costing 6.5MB, and past issues, the agency DB, and interview cards all sat in one file. Google Search Console failing to read an 11MB page is what surfaced it. The image became a single file and everything below the first screen moved into part files that are inserted in place when the page loads. If it grows again, the build warns at 1MB and fails past 1.5MB.
    <br/><br/>
    <strong>Scripts check the screen, not just my eyes</strong><br/>
    Fourteen headless-browser scripts verify tab layout, filter combinations, deep links, dark mode contrast, and horizontal overflow from 320px up, and stop the deploy when something breaks. Looking at screenshots comes after that.
---
