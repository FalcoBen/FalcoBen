# Fahd Benallal (FalcoBen)

Software engineering student at **1337** (Morocco, 42 Network). I like understanding systems from the ground up — sockets, processes, memory, containers — and building full-stack applications on top of that understanding. My work focuses on backend and infrastructure: authentication, reverse proxies, Docker, and an HTTP server written from scratch in C++.

**Open to internships:** Full-Stack (Node.js / NestJS) · Software Engineering · DevOps · QA & test automation

## Featured work

**[NexusCampus](https://github.com/FalcoBen/FalconexusCampusV-1)** — Student study workspace, team of 4 *(ft_transcendence)*
<!-- TODO: link this title to the public NexusCampus repository once it is public -->
Multi-service web platform on Docker Compose behind an nginx HTTPS gateway. My part: the **authentication module** (email verification, database-backed sessions where only the SHA-256 hash is stored, OAuth 2.0 with GitHub, Google and 42, TOTP two-factor with encrypted secrets and backup codes, GDPR export and deletion) and the **nginx gateway** (TLS, `auth_request` identity check, per-route rate limiting, security headers). Teammates built the study tools, chat, database layer and monitoring.
`TypeScript` `NestJS` `React` `PostgreSQL` `Prisma` `nginx` `Docker Compose`

**[HTTP/1.1 Server (Webserv)](https://github.com/FalcoBen/webserer_core)** — HTTP/1.1 server in C++, team of 2
A non-blocking web server with an edge-triggered epoll event loop, a resumable HTTP parser (chunked encoding, multipart uploads) hardened against request smuggling and path traversal, and CGI support. Along the way: found and fixed a TOCTOU race condition in CGI path resolution, and traced a memory growth issue under concurrent load using Massif.
`C++` `epoll` `HTTP/1.1` `CGI`

**[Inception](https://github.com/FalcoBen/inception)** — Docker infrastructure
Multi-container stack — nginx (TLS only), WordPress/PHP-FPM, MariaDB — built from custom Debian images on an isolated network, with Docker secrets and persistent named volumes, deployed inside a self-managed VM.
`Docker` `Linux` `Networking`

**[ray_tracer](https://github.com/FalcoBen/ray_tracer)** — Ray tracer in C
A small 3D renderer handling ray-sphere/plane intersections, lighting, and shadows — built without any graphics library.
`C` `Vector Math` `Rendering`

Other 42 projects (Minishell, Philosophers, unix_pipeline, libc and printf reimplementations, a buffered line reader, and the C++ modules) covered process management, concurrency, and low-level fundamentals along the way.

## Currently

Going deeper into DevOps — CI/CD pipelines and cloud fundamentals, after containers and Docker Compose — and looking for an internship starting in the coming months.

## Stack

**Languages:** `C` · `C++` · `TypeScript` · `JavaScript` · `Python` · `SQL`
**Backend & web:** `Node.js` · `NestJS` · `React` · `Tailwind CSS`
**Data:** `PostgreSQL` · `Prisma` · `PgBouncer` · `Redis`
**Infrastructure:** `Linux` · `Docker` · `Docker Compose` · `nginx` · `Git`

## Contact

[GitHub](https://github.com/FalcoBen) · [LinkedIn](https://www.linkedin.com/in/fahd-benallal-779403319) · [Email](mailto:fahdben771@gmail.com)
