# Hi, I'm Shani Hadad

Third-year Computer Science student at Ben-Gurion University of the Negev (B.Sc., expected 2027).
I build real products end to end, from low-level C/C++ to full-stack, cloud and AI agents.

**Open to student and junior software roles.**

[LinkedIn](https://linkedin.com/in/shanihadad) | [Email](mailto:shanihadad55@gmail.com) | [Vince live app](https://hiivince.pages.dev) | [Vince launch video](https://www.youtube.com/watch?v=U-7Ho6c6L10)

---

## Products I built

### [Vince](https://github.com/shanihadad55/vince-showcase): real-time driving and parking assistant (live)

A Hebrew, right-to-left PWA that tells drivers in one tap whether they may park or drive here right now: street parking, bus lanes and nearby lot prices.

- **Built with 30+ AI coding agents** (Claude Code, Codex, GPT, Grok) working in parallel, each on its own branch, coordinated through a task board, code review and a shared merge lock I designed.
- **Production:** CI/CD gated by **1,200+ tests**, a staging site with Playwright before/after screenshots, Cloudflare Workers and D1 (SQL), and an Oracle Cloud Ubuntu server (nginx) connected through Cloudflare Tunnel.
- **Data:** Node.js and Python ETL pipelines and LLM APIs with function calling, including OCR of street-sign photos.
- **Coverage:** 1,374 parking lots, 1,031 bus lanes and 770+ cameras across 117 cities.

[Try the app](https://hiivince.pages.dev) | [Showcase](https://github.com/shanihadad55/vince-showcase) | [Launch video](https://www.youtube.com/watch?v=U-7Ho6c6L10)

### [ComCut: Brand Commercial Video Editor](https://github.com/shanihadad55/brand-commercial-video-editor-showcase)

A browser-based editor for AI-generated brand ads, like CapCut meets Figma. You fix the one detail that bothers you without regenerating the whole video.

- Frame-accurate timeline, captions, and logo, text and graphic layers you can drag and resize.
- A local LLM (Qwen3 via llama.cpp) generates animated brand screens.
- MP4 export with React, Remotion, Node.js and FFmpeg; the preview and the export render through the same components.
- First project: [Vince's launch video](https://www.youtube.com/watch?v=U-7Ho6c6L10).

---

## Selected academic projects

| Project | What it shows | Stack |
|---|---|---|
| Distributed OCR Service on AWS | Manager–Worker system with workload-based scaling; a worker killed mid-task still returned all 24 results exactly once | Java, EC2, SQS, S3 |
| Real-Time Messaging Server & Client | TCP publish/subscribe over STOMP 1.2, Java server in Thread-per-Client and Reactor modes, multithreaded C++ client | Java, C++, Python, SQL |
| Linux Shell & ELF Loader | fork/exec, signals, pipes and IPC; a 32-bit ELF loader; C linked with x86 assembly | C, x86 Assembly |
| C++ Memory Management | Rule of Five, move semantics, a custom smart pointer and an LRU cache, verified with Valgrind | C++, STL |
| Parallel Linear Algebra Engine | Custom thread pool, read/write locks and atomic CAS | Java |
| Handwritten Document Comparison | Siamese CNN with triplet loss that finds changed words between handwritten pages, without OCR | Python, PyTorch, OpenCV |

Course code is not public. I'm happy to walk through any of it in an interview.

---

## Tech

- **Languages:** C, C++, Java, Python, JavaScript, TypeScript, SQL, x86 Assembly, Bash
- **Backend and cloud:** Node.js, REST/HTTP APIs, Cloudflare (Workers, Pages, D1), AWS (EC2, S3, SQS, EMR), nginx, Linux
- **AI:** multi-agent orchestration, LLM APIs, function calling, local LLMs, PyTorch, OpenCV
- **Engineering:** Git, GitHub Actions CI/CD, Playwright, Docker, Valgrind, gdb
