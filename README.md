# Hi, I'm Yang Li 👋

**Platform engineer by day ☀️ | building AI pipelines by night 🌙**

VP Technical Lead @ Barclays | MBA, MSc

> "Learn to conduct, not play": orchestrate AI, don't type every line yourself.

I build pipelines that take an idea all the way to something finished. AI does the typing, plain automated checks decide whether the work is done, and a person decides what ships. I started with software. Now the same approach makes films.

---

## 🚀 What I'm building now

### [sdlc-github](https://github.com/ly2xxx/sdlc-github): from a one-line idea to a reviewed pull request

A Claude plugin that runs a whole software development lifecycle on GitHub Actions. An Ollama model writes the intent, spec and plan, Claude builds the plan one phase at a time, and tests and security scans decide whether it is done. Claude never marks its own work.

It has built **more than 150 features** across my public repositories, each with its spec, plan and build log in the repository's `sdlc/` folder.

[How it works](https://ly2xxx.github.io/sdlc-github/sdlc-models.html) · [The workflows behind it](https://github.com/ly2xxx/.github) · Python, GitHub Actions, Claude Code, Ollama

### [vdlc-github](https://github.com/ly2xxx/vdlc-plugin): the same idea, for video

A Claude Code plugin that turns things people don't read into things people watch:

- **Your code base** becomes a page with a diagram and two short cartoons, one for people who don't code and one for a new developer.
- **A notebook sketch** becomes a picture book, then a cartoon with voices, sound and captions.
- **Today's news** becomes a stand-up episode. Two shows run every day: [Bounce Back](https://github.com/ly2xxx/yang_film_studio/tree/main/shows/sports-daily) on sport, in English and Chinese, and [Safe Mode](https://github.com/ly2xxx/yang_film_studio/tree/main/shows/tech-daily) on technology.

<a href="https://github.com/ly2xxx/yang_film_studio"><img src="assets/notebook-to-film.jpg" width="640" alt="A stick figure with jagged teeth drawn in a notebook, beside the cartoon character it became"></a>

[Watch the 1:15 film](https://github.com/ly2xxx/vdlc-plugin/blob/main/docs/explain/vdlc-plugin-for-everyone.mp4) · [Visit the film studio](https://github.com/ly2xxx/yang_film_studio) · Python, GitHub Actions, Claude Code, Ollama

---

## 🧪 Where it gets tested for real

### [gco](https://github.com/ly2xxx/gco): a golf league app with real players

Scores, handicaps, cups and team matches for the Glasgow Southside Chinese golf community. It was my first fully AI-assisted app to reach production. Since then the pipeline has added AI season summaries, a reader that fills in scores from a photo of the scorecard, and a LangGraph workflow that holds each player's card until an admin approves it.

[Open the app](https://gco-2026.streamlit.app/) · Python, Streamlit, LangGraph, Postgres

### [microservices-lab](https://github.com/ly2xxx/microservices-lab): a platform engineering lab on AWS

It started as the FlixTube sample app on Kubernetes and grew into a small platform. Terraform and GitHub Actions create and destroy an EKS cluster, with a person approving both. On it run:

- an LLM gateway (LiteLLM)
- a pod inspector with an AWS cost audit
- a live diagram of the cluster's AWS resources, with an AI tutor for the AWS Solutions Architect exam
- personal gco test instances that expire on their own

AWS EKS, Terraform, Kubernetes, LiteLLM, MCP, Playwright

---

## 🧰 Tools you can use today

| Project | What it does | Get it |
| :-- | :-- | :-- |
| [md-mcp](https://github.com/ly2xxx/md-mcp) | Gives any MCP-capable AI tool access to your local markdown files | [PyPI](https://pypi.org/project/md-mcp/) · [Docker Hub](https://hub.docker.com/r/ly2xxx/md-mcp) |
| [netshare](https://github.com/ly2xxx/netshare) | Shares a folder with your phone or VR headset over WiFi, by QR code | [PyPI](https://pypi.org/project/netshare/) |
| [QR-Greeting](https://qr-greeting.streamlit.app/) | Puts a personal greeting card, with its own theme and background, behind a QR code. It began as a side project inside netshare and is now its own website | [Make a card](https://qr-greeting.streamlit.app/) · [The 48-hour launch story](https://edisonideas.wordpress.com/2025/12/15/how-i-built-marketed-and-launched-a-product-in-48-hours-using-ai-no-team-required/) |
| [langgraph_ollama](https://github.com/ly2xxx/langgraph_ollama) | A multi-agent and RAG system that runs on local models | [Code](https://github.com/ly2xxx/langgraph_ollama) |

## 💡 How I work

- **Start from a real problem.** A golf league that needed scores, or a VR headset that needed files.
- **Let AI build and let checks judge.** A model's word that something works is not evidence.
- **Keep a person at the gate.** The final merge, the deployment and the publish button stay with me.
- **Keep it simple.** Small tools and plain files, until something bigger is needed.

## 🔎 More

[Portfolio](https://github.com/search?q=user%3Aly2xxx+topic%3Aportfolio&type=repositories) · [AI experiments](https://github.com/search?q=user%3Aly2xxx+topic%3Aai-experiment&type=repositories) · [Homelab](https://github.com/search?q=user%3Aly2xxx+topic%3Ahomelab&type=repositories) · [Learning notes](https://github.com/search?q=user%3Aly2xxx+topic%3Alearning&type=repositories) · [Blog](https://edisonideas.wordpress.com/)

<sub>sdlc-github and vdlc-github are free for noncommercial use.</sub>
