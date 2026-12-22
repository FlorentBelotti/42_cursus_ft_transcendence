<div align="left">

### 42_cursus_ft_transcendence![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Django](https://img.shields.io/badge/django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Three.js](https://img.shields.io/badge/threejs-black?style=for-the-badge&logo=three.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=Prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white)

<nav>

### Summary![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<ul>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#common-instructions">Common Instructions</a></li>
    <li><a href="#mandatory-part">Mandatory Part</a></li>
    <li><a href="#code-overview">Code Overview</a></li>
    <li><a href="#organization-and-task-distribution">Organization and Task Distribution</a></li>
    <li><a href="#execution-breakdown">Execution Breakdown</a></li>
    <li><a href="#conclusion">Conclusion</a></li>
    <li><a href="#thanks">Thanks</a></li>
</ul>
</nav>

### Introduction![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="introduction">

<div align="justify">

ft_transcendence is the last project of the 42 common core: a website where users play Pong against each other in real time. The subject sets a small mandatory base (a single-page application, a local Pong game and a tournament) and lets each team complete it with modules picked from a list: back-end framework, user management, remote players, AI opponent, security, monitoring, and more. We built it as a team of three, with a Django back-end, a front-end in plain JavaScript, a PostgreSQL database, and every service running in Docker containers behind Nginx.

</div>
</section>

### Common Instructions![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="common-instructions">

<ul>
    <li><strong>Backend:</strong> Python Django, through the Framework module (without it, the subject requires a back-end written without any framework).</li>
    <li><strong>Database:</strong> PostgreSQL, through the Database module.</li>
    <li><strong>Frontend:</strong> plain JavaScript, served as a single-page application: the browser's Back and Forward buttons must keep working.</li>
    <li><strong>Engine:</strong> the website must work on the latest stable version of Google Chrome, without unhandled errors or warnings.</li>
    <li><strong>Deployment:</strong> everything must run in Docker and start with a single command.</li>
    <li><strong>Security:</strong> passwords strongly hashed in the database, protection against SQL injections and XSS, HTTPS for every connection (wss for WebSockets), validation of every form and user input.</li>
    <li><strong>.env:</strong> credentials, API keys and environment variables stay in a <code>.env</code> file ignored by Git.</li>
</ul>
</section>

### Mandatory Part![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="mandatory-part">

<h4>Pong</h4>
<ul>
    <li>Two players must be able to play a live Pong game on the same keyboard. The Remote players module extends this to players on different computers.</li>
    <li>Players must be able to play a tournament, with a matchmaking system that announces who plays whom and in which order.</li>
    <li>A registration system: each player enters an alias at the start of a tournament, and aliases are reset for every new tournament (the Standard user management module replaces this with real accounts).</li>
    <li>Every player, the AI included, follows the same rules: same paddle speed, same field.</li>
    <li>The game must respect the aesthetic of the original Pong (1972).</li>
</ul>

<h4>Modules</h4>
<p>To attain 100% project completion, a minimum of 7 major modules is required. Two minor modules are equivalent to one major module.</p>

<details>
<summary>Modules listed in the subject</summary>

<ul>
    <li><strong>Web:</strong> use a framework to build the back-end (major), use a framework or a toolkit to build the front-end (minor), use a database for the back-end (minor), store the score of a tournament in the Blockchain (major).</li>
    <li><strong>User Management:</strong> standard user management, authentication, users across tournaments (major), implementing remote authentication (major).</li>
    <li><strong>Gameplay and User Experience:</strong> remote players (major), multiplayer with more than 2 players in the same game (major), add another game (major), game customization options (minor), live chat (major).</li>
    <li><strong>AI-Algo:</strong> introduce an AI opponent (major), user and game stats dashboards (minor).</li>
    <li><strong>Cybersecurity:</strong> WAF/ModSecurity with hardened configuration and HashiCorp Vault for secrets management (major), GDPR compliance options with user anonymization, local data management and account deletion (minor), two-factor authentication (2FA) and JWT (major).</li>
    <li><strong>DevOps:</strong> infrastructure setup for log management (major), monitoring system (minor), designing the back-end as microservices (major).</li>
    <li><strong>Graphics:</strong> use of advanced 3D techniques (major).</li>
    <li><strong>Accessibility:</strong> support on all devices, expanding browser compatibility, multiple language support, accessibility for visually impaired users, server-side rendering (SSR) integration (all minor).</li>
    <li><strong>Server-Side Pong:</strong> replacing basic Pong with server-side Pong and implementing an API (major), enabling Pong gameplay via CLI against web users with API integration (major).</li>
</ul>

</details>

<p>The modules we chose, and who took them, are listed in <a href="#organization-and-task-distribution">Organization and Task Distribution</a>.</p>
</section>

### Code Overview![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="code-overview">

```css
42_cursus_ft_transcendence/
├── django/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── src/
│   │   ├── transcendence/     # settings, URLs, ASGI entry point
│   │   ├── users/             # accounts, authentication, friends, invitations
│   │   ├── game/              # server-side Pong, matchmaking, tournaments, WebSockets
│   │   ├── views/             # page rendering
│   │   ├── templates/
│   │   ├── static/            # css, js, fonts, assets
│
├── nginx/
├── prometheus/
├── docker-compose.yml
├── docker-compose-monitoring.yml
├── ft_transcendence_subject.pdf
```

<h4>Services</h4>
<ul>
    <li><code>docker-compose.yml</code>: <code>db</code> (PostgreSQL 13), <code>redis</code> (channel layer for the WebSockets), <code>web</code> (Django served by Daphne in ASGI mode), <code>nginx</code> (reverse proxy on ports 80 and 443, serves static and media files) and <code>certbot</code> (TLS certificates).</li>
    <li><code>docker-compose-monitoring.yml</code>: Prometheus, Grafana, pgAdmin, and the exporters that feed Prometheus (PostgreSQL, Redis, Nginx, cAdvisor). Django exposes its own metrics through <code>django-prometheus</code>.</li>
</ul>

<h4>Back-end</h4>
<ul>
    <li><code>users/</code>: a custom user model (profile picture, nickname, ELO, wins and losses, match history, friends, Snake high score, online status computed from the last activity). Authentication uses JWT (<code>djangorestframework-simplejwt</code>, 5-minute access tokens and rotated 7-day refresh tokens). After a correct password, a one-time code is sent by email and must be entered to finish the login (2FA). Login with a 42 account goes through OAuth2 (<code>intra42_backend.py</code>). The app also handles password reset by email, account update and deletion, friends, game invitations and forfeits.</li>
    <li><code>game/</code>: the server-side Pong.
        <ul>
            <li><code>pongEngine.py</code>: paddle movement, ball physics, collisions, bounce angles, speed increase and score.</li>
            <li><code>pongLobby.py</code>: the matchmaking queue, which pairs players by ELO, plus direct invitations, disconnections and forfeits.</li>
            <li><code>pongTournament.py</code>: 4-player tournaments with semifinals, a final and a third-place match; ELO is updated from the final ranking.</li>
            <li><code>pongHelper.py</code>: game constants, game state creation and the ELO calculation.</li>
            <li><code>websockets/</code>: Django Channels consumers for matches (<code>ws/match/</code>), tournaments (<code>ws/tournament/</code>) and notifications (<code>ws/notifications/</code>), authenticated by JWT.</li>
            <li><code>pongAPI/</code>: REST endpoints to read the game status and score, join matchmaking and move a paddle.</li>
        </ul>
    </li>
    <li><code>views/</code>: renders each page from its Django template, so the single-page application receives server-rendered content.</li>
</ul>

<h4>Front-end</h4>
<ul>
    <li><code>dynamic.js</code>: the single-page application loader. It fetches the content of each page, loads and cleans up the scripts of the page, and keeps the browser history in sync.</li>
    <li><code>pongServer.js</code> and <code>tournamentClient.js</code>: the clients of online matches and tournaments.</li>
    <li><code>local.js</code>: a local Pong game for two players on the same keyboard (<code>Z</code>/<code>S</code> and the arrow keys).</li>
    <li><code>vsBot.js</code>: a game against the AI. The AI refreshes its view of the game once per second, predicts where the ball will hit its side, bounces included, and moves its paddle at the same speed as a player.</li>
    <li><code>snake.js</code>: a second game, a 3D Snake built with Three.js, with a saved high score.</li>
</ul>

<h4>Usage</h4>
<ul>
    <li>Create a <code>.env</code> file at the root (database, 42 OAuth keys, SMTP account for the 2FA emails, pgAdmin and Grafana credentials); it is not part of the repository.</li>
    <li>Start the stack with both Compose files: <code>docker-compose -f docker-compose.yml -f docker-compose-monitoring.yml up --build</code>. The <code>nginx</code> service depends on pgAdmin, Grafana and Prometheus, which are defined in <code>docker-compose-monitoring.yml</code>, so <code>docker-compose.yml</code> cannot start on its own.</li>
    <li>The Nginx and Certbot configurations target the <code>pong.ovh</code> domain used for the evaluation; they must be adapted to run elsewhere.</li>
    <li>Refer to page 6 of the subject (<code>ft_transcendence_subject.pdf</code>) to prepare for evaluation.</li>
</ul>
</section>

### Organization and Task Distribution![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="organization-and-task-distribution">

<p>We were three on this project. At the start, we split the modules as follows:</p>

<table>
    <tr>
        <th>Member</th>
        <th>Modules</th>
    </tr>
    <tr>
        <td><a href="https://github.com/FlorentBelotti">FlorentBelotti</a></td>
        <td>Major - Web: Backend framework (Python Django)<br>Minor - Web: Database (PostgreSQL)<br>Major - User: Standard user management<br>Major - User: Remote authentication<br>Minor - DevOps: Monitoring system<br>Minor - Accessibility: Server-side rendering, from the use of Django<br>Single-page application</td>
    </tr>
    <tr>
        <td><a href="https://github.com/romlambe">romlambe</a></td>
        <td>Minor - Web: Frontend toolkit (Bootstrap)<br>Major - AI-Algo: AI opponent<br>Major - Gameplay: Remote players<br>Major - Server-Side Pong: Server-side Pong and API<br>Major - Gameplay: Another game (Snake)</td>
    </tr>
    <tr>
        <td><a href="https://github.com/Luberlu42">Luberlu42</a></td>
        <td>Major - Cybersecurity: Two-factor authentication and JWT<br>Minor - Cybersecurity: GDPR compliance</td>
    </tr>
</table>

<p>The split moved during the project. In the commit history, the server-side Pong (<code>game/</code>, <code>pongServer.js</code>, <code>tournamentClient.js</code>) and the single-page application loader were mostly committed by FlorentBelotti; the AI opponent, the local game, the Snake and a large part of the CSS by romlambe; the Nginx and Prometheus configurations by Luberlu42 and from the deployment server.</p>
</section>

### Execution Breakdown![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="execution-breakdown">

<p>My part of the project, as it appears in the code:</p>
<ol>
    <li>
        <strong>Django back-end and users:</strong>
        <p>The Django project, the page views, the REST API of the users and the 42 OAuth2 login, with JWT authentication shared by the HTTP API and the WebSockets (<code>gameMiddleware.py</code>).</p>
    </li>
    <li>
        <strong>Single-page application:</strong>
        <p><code>dynamic.js</code> loads every page without a full reload, starts and stops the scripts of each page (games included), and handles the browser history.</p>
    </li>
    <li>
        <strong>Server-side Pong:</strong>
        <p>The game runs on the server: the engine computes each frame, the WebSocket consumers receive the players' inputs and send back the game state, and the lobby pairs players by ELO or through invitations.</p>
    </li>
    <li>
        <strong>Tournaments:</strong>
        <p>The 4-player bracket (semifinals, final and third-place match), the progression of the players between rounds, forfeits, and the ELO update from the final ranking.</p>
    </li>
</ol>
</section>

### Conclusion![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="conclusion">

<p>ft_transcendence closes the common core and leaves C behind: a web framework, a database, real-time communication through WebSockets, authentication, and a deployment made of about a dozen containers. With three people working on the same codebase for several months (January to May 2025), it was also a lesson in splitting work, merging branches and adapting the initial plan to what each part really required.</p>
</section>

### Thanks![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="thanks">

<p>Thanks to <a href="https://github.com/romlambe">romlambe</a> and <a href="https://github.com/Luberlu42">Luberlu42</a> for building this project with me.</p>
</section>

</div>
