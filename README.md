# Hi, I'm Bjarne 👋

**C# / .NET full-stack developer · 10 years teaching programming and game development · open to remote work and relocation**

📁 **[See my portfolio on lundqwist.se](https://lundqwist.se/portfolio)**

I build web applications, apps and games, mostly in C# and .NET, and I run them myself on servers at home.

Before that I spent a decade teaching programming, game development and digital media to upper secondary and adult students in Sweden. I designed and led full programmes, including a game-focused fourth-year engineering programme. My students won national game development awards, and I was twice nominated for Sweden's Teacher of the Year. Before teaching, I worked in IT and network operations, running servers for a company with offices in four countries and working as a network operations engineer at Telia.

Right now I'm studying **Full-Stack C# .NET** at Lexicon and **C++** at YrkesAkademin.

## 🔍 Looking for

Remote roles anywhere in the world are my first choice, and I'm open to relocating within Sweden or abroad for the right office job:
- C# / .NET and Unity development
- Technical education, curriculum development and developer training

## 🏗️ Architectures I've built

| Project | How it's put together |
|---|---|
| **[lundqwist.se](https://lundqwist.se)**<br>[source](https://github.com/Lundqwist/Website2.0) | **One small app, pre-rendered.** An ASP.NET Core 10 API with EF Core and MySQL serves a React front end that is pre-rendered at build time, self-hosted in Docker on a NAS. It replaced my first MVC site in stages, with the old addresses redirected. The README explains how it works. |
| **[AI Jobsearch](https://lundqwist.se/portfolio/ai-jobsearch)**<br>private repo | **A local model that has to prove its claims.** A Windows program in .NET 10 and WPF, with EF Core and SQLite, that finds job ads and scores them against my experience with Gemma 3 in Ollama. Anything the model claims about an ad needs a quote, and the program checks that the quote is really there. It fills in application forms with Playwright but cannot press Send. Over 300 xUnit tests. |
| **[LunaStudy](https://lundqwist.se/portfolio/lunastudy)**<br>[source](https://github.com/Lundqwist/LunaStudy) | **A tested core behind a web-style desktop app.** A study program for certification exams in .NET 10, WPF and Blazor Hybrid. Study material is plain Markdown, and a local model in Ollama can write new questions, each checked by a second pass before it is used. |
| **[AI Workbench](https://lundqwist.se/portfolio/ai-workbench)**<br>[source](https://github.com/Lundqwist/AiProjects) | **Local AI with a router and experts.** A Windows program in Python (PySide6) where a router sends each question to the right local model with only the tools it needs. It answers from documents with cited sources (RAG), reads invoices, researches the web and talks. Actions outside a safe list need a click on screen. promptfoo tests check the answers; the first run found three bugs and took the document answers from 80 % to 100 %. |
| **[Bacchus Shipping](https://lundqwist.se/portfolio/bacchus-shipping)**<br>[source](https://github.com/Lundqwist/Bacchus-Shipping) | **Web API and single-page app.** A drinks shop with home delivery, built by a team of three: ASP.NET Core on .NET 10, EF Core, MySQL, React and TypeScript. It has role-based access for customers, staff and drivers, and the business rules are covered by xUnit tests. I also [deployed it to Azure](https://github.com/Lundqwist/Bacchus-Shipping/pull/48) with GitHub Actions and no stored passwords; the demo is now offline. |
| **[LunaReader](https://lundqwist.se/portfolio/lunareader)**<br>private repo | **One shared core, three apps.** A comic and book reader where the logic lives in a tested .NET 10 library. On top of it are Android and Windows apps in .NET MAUI and a VR app for the Valve Index in StereoKit. |
| **[Urworld](https://urworld.lundqwist.se)**<br>private repo | **Data-driven and moddable.** A 3D RPG in Godot 4, made with Andreas Johansson. All content is JSON with namespaced IDs, the base game is itself a mod, and other mods are written in Lua. It is designed around an authoritative server. The first single-player test is playable; multiplayer is still to come. |
| **[Network Dashboard](https://github.com/Lundqwist/NetworkDashboard)** | **Agents and a central server.** Small Python agents report from each machine to a Node.js server that keeps all credentials away from the browser. A [Samsung TV app](https://github.com/Lundqwist/TvDashboard) reads the same data through a read-only feed. |

## 🛠️ Skills

- **Languages:** C#, TypeScript/JavaScript, Python, SQL, C++, Lua, GDScript, HTML/CSS
- **Back end:** ASP.NET Core (minimal APIs, Web API, MVC), Entity Framework Core, YARP, cookie authentication and role-based access
- **Front end and apps:** React, Vite, Tailwind CSS, .NET MAUI (Android and Windows), Blazor Hybrid, WPF, WinForms, StereoKit (VR)
- **Databases:** MySQL/MariaDB, SQL Server, SQLite
- **Testing:** xUnit, promptfoo for AI answers
- **Cloud and operations:** Docker, GitHub Actions, Azure App Service and Azure SQL, Linux, Windows Server, networking, WireGuard, reverse proxies and HTTPS
- **AI:** RAG, agents with tools, local models with Ollama, speech recognition and voices, evaluation. I also use Claude Code as a development tool, with review and tests
- **Games:** Unity, Godot, game programming, level design, 2D/3D animation
- **Teaching:** course and programme design, mentoring, explaining complicated things so they make sense

## 📂 More projects

- **[Smart Asset Tracking](https://github.com/Lundqwist/Smart-Asset-Tracking):** a .NET 10 console app with EF Core and SQL Server: roles, currencies, reports and 54 tests
- **[SQL First](https://github.com/Lundqwist/SQL_First):** a school manager where every database call is hand-written SQL, with no ORM
- **[StoryMaker](https://github.com/Lundqwist/StoryMaker)** and **[Lunar Journal](https://github.com/Lundqwist/LunarJournal):** a World of Warcraft addon in Lua that records your adventures, and a Windows program in C# that has an AI of your choice turn them into a story
- **[LunaDisplay](https://lundqwist.se/portfolio/lunadisplay):** a picture-frame app in .NET MAUI that gives every image its fair turn (private repo)

There is more in [my portfolio](https://lundqwist.se/portfolio).

## 📫 Contact

- 🌐 [lundqwist.se](https://lundqwist.se) · [CV](https://lundqwist.se/CV)
- 💼 [linkedin.com/in/lundqwist](https://linkedin.com/in/lundqwist)
- ✉️ bjarne@lundqwist.se
- ☕ [buymeacoffee.com/lundqwist](https://buymeacoffee.com/lundqwist)
- 🇸🇪 Nässjö, Sweden (CET/CEST) · Swedish & English
