# hey, I’m Tony 👋

I’m binaryYuki on GitHub. I study computer science at King’s College London, write Go, Python, Rust and Java, and run a blog at [catyuki.com](https://www.catyuki.com).

Most of my debugging starts with two answers that should match and don’t. The browser gets a `401` for `dashboard.js`, the pod returns `200` for the same file, and the bug is somewhere in between. So if you ever want to compare CDN behaviour, send me a `curl` command. I’ll probably run it.

### What I’ve been up to

🎵 **[Rhythm Realm](https://rr.gdueca.com)** is a music practice app I work on. One detail I like is how singing practice works. Your device figures out the pitch while you sing, so your recording stays with you. Lately I’ve been working on the AI side. Getting a model to write a new exercise is one thing. Getting it to write one the app can actually play has been the interesting bit.

🐈 **[Moonlight and Snow](https://www.catyuki.com)** is my blog. Running it also gives me somewhere to try things out. Recently I’ve been comparing CDN routes and checking which files actually arrive Brotli-compressed. Yes, that included a PDF.

🛠️ **TestClaw** is my final-year project at King’s. I’m working with TG0 on it this year, so there’s some hardware mixed in with all the backend work for a change.

📮 **[PawPoint](https://github.com/binaryYuki/pawpoint)** is my fork of [icco/reportd](https://github.com/icco/reportd). It collects what browsers report about a site: CSP violations, crashes, Web Vitals and Network Error Logging. I added MySQL storage, GitHub sign-in, a storage cap, and ingestion that replies right away and writes to the database in batches, so a slow database never holds up a browser. The part I use most is API projects. An API has no pages to measure, so it keeps only NEL reports and turns them into a success rate, weighted by each browser’s sampling rate, plus a breakdown of where requests failed: DNS, connection or application. It still pulls in upstream changes every day.

🐾 **[PawPulse](https://github.com/binaryYuki/pawpulse)** is a small Rust agent that runs on every node of my Kubernetes clusters. An uptime check from outside only sees the front door. It can’t tell you that a Service has no healthy backend on one particular node. PawPulse checks from the inside. It counts each Service’s ready backends on its own node and sends heartbeats to Better Stack and Pulsetic, with no Prometheus stack needed. When something goes down, the alert already says why, for example `connection refused in 0.01s; ready 0/2; restarts 7; oom_killed`. It runs in production on my clusters now.

### Around the web

You can reach me at [hello@catyuki.com](mailto:hello@catyuki.com) or find me on [LinkedIn](https://www.linkedin.com/in/tingzhanghuang/). I graduate in 2027 and I’m open to SWE or SRE roles in the UK or Malta. [Here’s my CV](https://oss.catyuki.com/cv.pdf).

<details>
  <summary>For the graphs 👀</summary>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=binaryyuki&theme=radical" />
    <img src="https://github-stats-extended.vercel.app/api?username=binaryyuki&theme=default" alt="GitHub stats" height="155" />
  </picture>
  <img src="./profile/top-langs.svg" alt="Languages in my public repositories" height="155" />

  <img src="https://github-readme-activity-graph.vercel.app/graph?username=binaryyuki&theme=minimal&hide_border=true" alt="Contribution graph" />
</details>
