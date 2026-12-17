![Evans — Full-stack developer based in Norway](https://raw.githubusercontent.com/Evans-portfolio/.github/main/profile/banner.svg)

I build web applications with Go and TypeScript. My projects explore how to keep live displays in sync, rank recommendations and deploy services on Kubernetes.

[Applications](#applications) · [Cloud and DevOps](#cloud-and-devops) · [Security](#security)

## Applications

### [RaceStream Control](https://github.com/Evans-portfolio/RaceStream-Control)

**Node.js · Express · Socket.IO**

Race officials record laps and change flags from separate screens. Socket.IO sends updates to the public leaderboard so spectators can follow the gaps between drivers.

[![RaceStream leaderboard showing four drivers, lap times and gaps](https://raw.githubusercontent.com/Evans-portfolio/RaceStream-Control/main/screenshots/results.png)](https://github.com/Evans-portfolio/RaceStream-Control)

### [Match-Me](https://github.com/Evans-portfolio/match-app)

**React · TypeScript · Prisma · PostgreSQL**

Match-Me scores each person against the other’s preferences and averages both scores. The [API testing guide](https://github.com/Evans-portfolio/match-app/blob/main/API-TESTING.md) covers profile visibility and access controls.

[![Match-Me discovery screen with three suggested profiles](https://raw.githubusercontent.com/Evans-portfolio/match-app/main/docs/recommendations.png)](https://github.com/Evans-portfolio/match-app)

### [Arena Ping Pong](https://github.com/Evans-portfolio/arena-pingpong-game)

**JavaScript · Node.js · WebSockets**

Up to four players join a private room and defend their side of the arena. WebSockets keep paddle movements in sync as players compete to be the last one standing.

[![A four-player Arena Ping Pong match in progress](https://raw.githubusercontent.com/Evans-portfolio/arena-pingpong-game/main/screenshots/arena-06-live-gameplay.webp)](https://github.com/Evans-portfolio/arena-pingpong-game)

### [BookForum](https://github.com/Evans-portfolio/bookforum)

**Go · SQLite · HTML templates**

Readers browse discussions by category, post reviews and vote on replies. Go renders each thread from posts, comments and votes stored in SQLite.

[![BookForum categories and recent reader discussions](https://raw.githubusercontent.com/Evans-portfolio/bookforum/main/screenshots/forum.png)](https://github.com/Evans-portfolio/bookforum)

### [Cars Viewer](https://github.com/Evans-portfolio/cars)

**Go · Node.js · Express**

Drivers can filter models and compare specifications side by side. A Go server fetches vehicle data from an Express API and keeps selections in a browser cookie.

[![Cars Viewer comparing three sedans by engine, power and drivetrain](https://raw.githubusercontent.com/Evans-portfolio/cars/main/screenshots/compare.png)](https://github.com/Evans-portfolio/cars)

**More frontend work** · [React Concept Framework](https://github.com/Evans-portfolio/react-concept-framework) explores virtual DOM rendering, state and routing in JavaScript.

## Cloud and DevOps

**[Voyager](https://github.com/Evans-portfolio/voyager)** documents an Azure migration using Terraform, Kubernetes and Argo CD. The project covers separate test and production environments and deployment troubleshooting.

- [GitOps Galaxy](https://github.com/Evans-portfolio/gitops-galaxy) — GitOps deployment pipelines
- [Cluster Chronicles](https://github.com/Evans-portfolio/cluster-chronicles) — Kubernetes cluster operations
- [Cloud Cartographer](https://github.com/Evans-portfolio/cloud-cartographer) — cloud deployment and operating cost estimates

## Security

My [Bug Bounty Lab case study](https://github.com/Evansnave1/Penetration_testing/tree/main/bug-bounty) documents authentication, SQL injection and file upload issues in an isolated DVWA lab. It explains the impact of each finding and how to fix it.

[Explore the penetration testing repository](https://github.com/Evans-portfolio/Penetration_testing)

### Security labs

- [Polymorphic](https://github.com/Evans-portfolio/Evans-portfolio/tree/main/security/polymorphic) — authenticated encryption, key agreement and signatures in Go, with tests
- [Encrypt-o-matic](https://github.com/Evans-portfolio/Evans-portfolio/tree/main/security/encrypt-o-matic) — C# cipher demo with round-trip and tamper checks
- [Binary Fusion Lab](https://github.com/Evans-portfolio/Evans-portfolio/tree/main/security/binary-fusion) — Python Mach-O header inspector with two C examples

[Back to applications ↑](#applications)
