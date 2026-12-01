# Arush Jain

I study CS at IIIT-Bangalore. I like backend, infra, security and getting ML to run on small devices, especially things that probably shouldn't work offline but do.

## Stuff I've built

### [SAKSHI](https://github.com/ArushJain-697/namma-ai) · won Namma AI Hackathon 2026

A tutor that lives on a Raspberry Pi 5 with the internet off. Most quizzes tell you that you're wrong. This one tries to figure out *why*.

Give it a textbook passage and it writes a summary and a quiz where the wrong options are mistakes students actually make, drawn from a graph of 4,080 of them. Pick one and it works out what you probably believe, explains it, and keeps coming back to it on later days until it's gone.

All of it runs on the Pi's CPU, using our own fine-tuned 0.6B model (469 MB) on ExecuTorch. I built it with Trishanu Mazumdar and Vishnu Suhas Chinta. We took home ₹1,50,000 and got felicitated at Bengaluru Tech Summit 2026.

### [Dwarpal](https://github.com/ArushJain-697/Dwarpal)

My own mini Cloudflare, written on raw Node.js `http`. Every request gets rate-limited, checked for SQL injection, XSS, path traversal, command injection and SSRF, then sent to a healthy backend. If a backend starts failing, a circuit breaker pulls it out.

In my stress run it did about 14k requests a second with a p99 of 14 ms. There's a dashboard with attack buttons, so you can hit it yourself and watch it say no.

### [OMEN](https://github.com/ArushJain-697/Offline-mesh-emergency-network)

For when the towers are down. Laptops on one phone hotspot find each other and chat with no router, internet or server. I built it with Manvik, in C.

Everything is encrypted, even discovery, so without the password you can't tell the mesh is there. Messages hop through other laptops to reach far ones, and wait for anyone who's offline. Packets are already sized for LoRa radio, which is where we want to take it next.

### [SEAM](https://github.com/ArushJain-697/SIH-2026) · Smart India Hackathon 2026 (NTRO)

Our security assessment of WorldMonitor, a big open-source app. We didn't want a slide deck of claims, so every finding comes with a script that reproduces it.

We went through 365 endpoints, rebuilt two of the app's published vulnerabilities to prove our method catches them, and found 10 defences that held. No new vulnerability, and the report says so. We wrote our own CVSS 4.0 calculator too, and it matches the official one on 2000 out of 2000 random tests. [Live report](https://arushjain-697.github.io/SIH-2026/)

### [Sicari.works](https://sicari.works)

A job board dressed up as a 1950s Las Vegas crime syndicate. Jobs are heists, applicants are sicarios, and the server ranks everyone by how well their skills fit the crew.

We built it at Hacknite. I self-host it on an Azure VM with Nginx, PM2 and Cloudflare, to learn what running something in production is actually like.

## Stack

Node.js, Python, C, MySQL, PostgreSQL, Redis, PyTorch, ExecuTorch, Docker, Nginx, Cloudflare, GitHub Actions

## Find me

[LinkedIn](https://www.linkedin.com/in/arush-jain-42054a385/) · [Resume](https://github.com/ArushJain-697/ArushJain-697/raw/main/RESUME.pdf) · [Email](mailto:arushjain.work697@gmail.com)
