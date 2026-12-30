# Hi, I'm Alexander

Junior fullstack developer in Stockholm. I recently finished the two-year Webmaster programme at Högskolan Väst, and I build full-stack apps with **React, TypeScript, Next.js and PostgreSQL**, and most recently with **C# and .NET on Azure**. Before that I worked as a service technician and with heavy machinery.

I care about the parts that make an app hold up for real users: auth and access control, validation on the server, accessibility, tests and CI.

**Open to junior frontend and fullstack roles.** Reach me at [alexander.jonasson94@gmail.com](mailto:alexander.jonasson94@gmail.com) or on [LinkedIn](https://www.linkedin.com/in/alexander-jonasson-90a192446/).

## Projects

### [FieldOps](https://github.com/alexanderjonasson/fieldops)

Try the [live demo](https://fieldops-drab-three.vercel.app) as dispatcher, technician or customer, no account needed.

Service orders for companies that service heavy machinery, built in a team of two with [Niklas](https://github.com/Niklaskarlsson-1). The dispatcher creates and assigns orders, the technician works through checklists, photos and hours on the phone, and the customer follows their machines and reports faults in a portal. We worked like a real team: issues on a project board, ADRs for every decision, a shared Zod contract merged before the features that used it, and over 90 pull requests, most of them reviewed by the one who did not write the code. Every query is scoped to the organization, editable rows use optimistic locking, and CI runs unit, integration and Playwright tests. v1.0.0 is released, with Lighthouse 99–100 in production.

`React` `Vite` `TypeScript` `Express` `PostgreSQL` `Prisma` `Better Auth` `TanStack Query` `Zod` `Playwright`

### [Hourmark](https://github.com/alexanderjonasson/hourmark)

Try the [live app](https://hourmark.azurewebsites.net) as owner or driver, no account needed. The free server sleeps, so the first visit can take a minute.

My first .NET project, about something I know from my years as a service technician: machines are serviced by running hours. Owners and drivers enter hours, and the app forecasts which day each service is due. The calculation is a plain C# class with its own tests, and the API is tested against a real SQL Server. Drivers are let in with a one-time link and can only enter hours. GitHub Actions deploys to Azure without a stored password. Built with Claude Code.

`C#` `.NET 10` `ASP.NET Core` `EF Core` `SQL Server` `Azure` `React` `TypeScript` `Playwright`

### [Consumer Rights RAG](https://github.com/alexanderjonasson/consumer-rights-rag)

Try the [live demo](https://consumer-rights-rag.vercel.app). Its answers are recorded, since every new answer costs API credit.

My first Python project. Ask about Swedish consumer law in your own words and get an answer that cites the exact law passages it is based on, or a plain "not found" when the laws don't cover it. The laws are split by section, embedded locally and searched with pgvector, and Claude answers only from the passages it is given. An evaluation suite measures search and answers. On 30 questions that were never used to tune the search, the right passage is among the top five for 27 (90 %). All six questions outside the laws are declined. CI fails if search quality drops.

`Python` `FastAPI` `PostgreSQL` `pgvector` `Claude API` `React` `TypeScript` `Docker` `Playwright`

### [Bookwell](https://github.com/alexanderjonasson/Bookwell)

Try the [live demo](https://bookwell-zeta.vercel.app).

A booking app for small businesses. Customers book times for services, admins manage services and opening times. Auth with roles, double bookings blocked in the database, time zones handled across daylight saving time, WCAG 2.1 AA checked with axe, unit and end-to-end tests in CI.

`Next.js` `TypeScript` `PostgreSQL` `Prisma` `Better Auth` `Playwright` `Vitest`

### [Brushwise](https://github.com/alexanderjonasson/Brushwise)

Try the [live demo](https://brushwise.vercel.app).

An AI painting coach for miniature hobbyists. Upload a photo of a painted miniature and get feedback, or get painting recipes built from the paints you own. Structured AI answers validated with Zod, image analysis, daily cost limits that hold up under simultaneous requests, and a human in the loop before AI suggestions are saved.

`Next.js` `TypeScript` `Claude API` `PostgreSQL` `Prisma` `Vercel Blob`

### [Crusade Ledger](https://github.com/alexanderjonasson/crusade-ledger)

Try the [live demo](https://crusade-ledger.vercel.app) or install the [Android app](https://github.com/alexanderjonasson/crusade-ledger/releases/latest).

A Warhammer 40K army builder for web and Android, with its own REST API. Armies are checked against the game's rules as you build them, and can be saved and shared with a public link. Accounts with JWT and roles, an admin page with usage statistics, and a demo admin anyone can try, since the data resets itself every night. Tested at three levels: Jest for the app, Vitest against a real in-memory MongoDB for the API, and Playwright end-to-end tests in CI.

`React Native` `Expo` `Express` `MongoDB` `TypeScript` `Jest` `Playwright`

### [Job Tracker](https://github.com/alexanderjonasson/job-tracker)

Try the [live demo](https://job-tracker-topaz-xi.vercel.app).

My first full-stack app, which I use in my own job search. Each application has a timeline from applied to interview to offer, and the app shows which companies have gone two weeks without an answer. Accounts where every query is scoped to the signed-in user, and a demo that gives each visitor an account of their own. The whole app (database, migrations and Next.js) starts with one Docker Compose command, and CI starts it the same way and runs Playwright tests against it.

`Next.js` `TypeScript` `PostgreSQL` `Prisma` `Better Auth` `Docker` `Playwright`

### Smaller React projects

[N-Puzzle](https://github.com/alexanderjonasson/n-puzzle), a sliding puzzle with solvable shuffles and keyboard play. [Weather App](https://github.com/alexanderjonasson/weather-app), city search with autocomplete and a three-day forecast from OpenWeather. [TableTube](https://github.com/alexanderjonasson/tabletube), a Warhammer-themed YouTube client from a course project.

## Tech

- **Frontend:** React, Next.js, React Native, Vite, TypeScript, TanStack Query, Tailwind CSS
- **Backend:** C#, ASP.NET Core, EF Core, SQL Server, Node.js, Express, Server Actions, Python, FastAPI, PostgreSQL, pgvector, Prisma, MongoDB
- **Testing and tools:** xUnit, Vitest, Jest, pytest, Playwright, GitHub Actions, Docker, Azure, Vercel, Render, Neon, Git
