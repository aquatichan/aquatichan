<p align="center">
  <img src="assets/garden-header.svg" width="100%" alt="aquatichan: a night garden of swaying flowers" />
</p>

<table>
  <tr>
    <td valign="top" width="33%">
      <img src="ascii-animation.gif" width="100%" alt="welcome to aquatichan's page" />
    </td>
    <td valign="top">
      <h2 align="center">aquatichan:~$ whoami</h2>
      <p align="center">
        16, htx · math competitions, web apps, ai startups, and too many browser tabs
        <br /><br />
        🦄 lets make a unicorn together: aaronhanqin[at]gmail[dot]com 🚀
        <br /><br />
        <i>math and research by day, sloppy-yet-functional repos by night</i>
      </p>
      <h2 align="center">technical skills</h2>
      <p align="center">
        <img src="https://skillicons.dev/icons?i=py,java,html,css,js,react,ts,latex" />
        <br />
        <img src="https://skillicons.dev/icons?i=git,sqlite,mysql,lua,swift,vite,npm,cloudflare" />
      </p>
    </td>
  </tr>
</table>

<img src="assets/vine-divider.svg" width="100%" alt="" />

<h2 align="center">🌼 receipts</h2>

<div align="center">

| result | where | project |
|:--|:--|:--|
| 2nd of 1,000+ projects | Veritas AI International High School Hackathon | septris |
| 2nd overall | IceHacks 2026 | septris |
| 2nd of 285 projects | DSH Hacks V2, AI x Healthcare | upright |
| Best Use of Science (Houston local award) | NASA Space Apps Challenge 2026 | terragauge |
| 4th in TX-07 | Congressional App Challenge 2025 | ecoisland |

</div>

<img src="assets/vine-divider.svg" width="100%" alt="" />

<h1 align="center">🌷 built with the team</h1>
<p align="center"><sub>hackathon and startup projects i build with friends in houston. the diagrams are how the code actually flows.</sub></p>

### 🛰️ terragauge houston · [repo](https://github.com/miheerparasnis-max/TerraGauge-Houston)

> which houston neighborhoods should get checked first for sinking ground, and why?

fuses nasa radar, gps stations, groundwater wells and fema flood zones into 1 km cells, then ranks them with rules you can read and a confidence label on every cell.

```mermaid
%%{init: {'theme':'base','themeVariables':{'lineColor':'#7d8590','fontFamily':'ui-monospace, SFMono-Regular, Menlo, monospace','fontSize':'14px'}}}%%
flowchart LR
  A[NISAR GUNW<br/>radar pairs]:::src --> I[ingest +<br/>validate]:::step
  B[OPERA DISP-S1<br/>2016 to 2021]:::src --> I
  C[HoustonNet<br/>GPS]:::src --> I
  D[USGS wells +<br/>extensometers]:::src --> I
  E[FEMA flood<br/>zones]:::src --> I
  I --> G{structural<br/>gate}:::gate
  G -->|fails| X[rejected,<br/>never joined]:::warn
  G -->|passes| R[re-reference to<br/>stable GPS + ramp removal]:::step
  R --> K[priority +<br/>confidence rules]:::step
  K --> API[python API<br/>/v1/cells]:::out
  K --> W[react +<br/>maplibre map]:::out
  classDef src fill:#cfe8ff,stroke:#5b8fc7,color:#10223a
  classDef step fill:#e6dcff,stroke:#8a72d6,color:#221a3d
  classDef gate fill:#ffe08a,stroke:#c9a227,color:#3a2e05
  classDef out fill:#c9f0e3,stroke:#3f9e86,color:#0f3329
  classDef warn fill:#ffd6e0,stroke:#d9718c,color:#3d0f1c
```

- opera velocity vs. gps vertical rate at 105 held-out stations: r = 0.66, median miss 1.7 mm/yr
- ramp removal cut frame-wide nisar scatter from 13–43 mm down to 3–10 mm
- the map refuses to print a subsidence rate when the radar network can't support one, and says why

### 🫀 septris · [live demo](https://septris.vercel.app)

> icu nurses get about five deep chart reviews a shift. which beds should they open first?

```mermaid
%%{init: {'theme':'base','themeVariables':{'lineColor':'#7d8590','fontFamily':'ui-monospace, SFMono-Regular, Menlo, monospace','fontSize':'14px'}}}%%
flowchart LR
  H[hourly ICU<br/>stay data]:::src --> L[LightGBM]:::step
  H --> N[recurrent net<br/>reads the stay<br/>hour by hour]:::step
  L --> B[blended<br/>risk score]:::gate
  N --> B
  B --> Q[ranked<br/>bed queue]:::out
  Q --> R[top 5 charts<br/>reviewed per shift]:::out
  classDef src fill:#cfe8ff,stroke:#5b8fc7,color:#10223a
  classDef step fill:#e6dcff,stroke:#8a72d6,color:#221a3d
  classDef gate fill:#ffe08a,stroke:#c9a227,color:#3a2e05
  classDef out fill:#c9f0e3,stroke:#3f9e86,color:#0f3329
```

- tested on 40,336 de-identified icu stays with a pre-registered, leakage-tested, cross-hospital split
- in a simulated 20-bed icu with the same 5 reviews, it flags about 2x as many sepsis cases 6 to 12 hours before onset as random review
- retrospective research prototype only. not deployed, not medical advice

### 👟 thermyx · [repo](https://github.com/Thermyx/Thermyx) · [waitlist](https://thermyx.web.app/)

> a smart insole for people working outside in houston heat.

i'm co-founder and cto, and i wrote the repo: the ios app, the alert relay backend, and the firmware.

```mermaid
%%{init: {'theme':'base','themeVariables':{'lineColor':'#7d8590','fontFamily':'ui-monospace, SFMono-Regular, Menlo, monospace','fontSize':'14px'}}}%%
flowchart LR
  S[thermistors +<br/>3 pressure pads<br/>heel, arch, forefoot]:::src --> F[XIAO ESP32-C3<br/>firmware]:::step
  F -- BLE notify<br/>12 B v1 / 18 B v2 --> B[ThermyxBLEService]:::step
  B --> M[ThermyxReading]:::gate
  M --> V[live screens]:::out
  M --> H[history store]:::step
  H --> D[insights<br/>charts]:::out
  V --> A[(alert relay<br/>node + sqlite)]:::out
  classDef src fill:#cfe8ff,stroke:#5b8fc7,color:#10223a
  classDef step fill:#e6dcff,stroke:#8a72d6,color:#221a3d
  classDef gate fill:#ffe08a,stroke:#c9a227,color:#3a2e05
  classDef out fill:#c9f0e3,stroke:#3f9e86,color:#0f3329
```

- one write path for readings: nothing cached, nothing interpolated
- versioned wire protocol, so a v1 and v2 insole can talk to the same app
- watchers need a one-time pairing code and expire after 90 days; sms is off by default
- demo mode with simulated insoles while the hardware revision is being finished
- 2026 congressional app challenge entry (TX-07). not a medical device

### 🌀 bayoubridge

> helping houston families and caseworkers turn hurricane and flood paperwork into next steps.

```mermaid
%%{init: {'theme':'base','themeVariables':{'lineColor':'#7d8590','fontFamily':'ui-monospace, SFMono-Regular, Menlo, monospace','fontSize':'14px'}}}%%
flowchart LR
  U[family uploads<br/>documents<br/>EN / ES]:::src --> E[claude agents<br/>extract fields,<br/>linked to evidence]:::step
  E --> RU[deterministic<br/>rules]:::gate
  RU --> P[possible<br/>assistance pathways]:::step
  P --> HA{human<br/>approval}:::warn
  HA --> S[submission]:::out
  classDef src fill:#cfe8ff,stroke:#5b8fc7,color:#10223a
  classDef step fill:#e6dcff,stroke:#8a72d6,color:#221a3d
  classDef gate fill:#ffe08a,stroke:#c9a227,color:#3a2e05
  classDef out fill:#c9f0e3,stroke:#3f9e86,color:#0f3329
  classDef warn fill:#ffd6e0,stroke:#d9718c,color:#3d0f1c
```

- english and spanish the whole way through
- nothing high-stakes gets submitted without a person approving it
- 79 automated tests on the core workflows

### 🧓 upright

> a phone web app where a family member walks an older adult through the cdc steadi fall-risk tests.

```mermaid
%%{init: {'theme':'base','themeVariables':{'lineColor':'#7d8590','fontFamily':'ui-monospace, SFMono-Regular, Menlo, monospace','fontSize':'14px'}}}%%
flowchart LR
  F[family member<br/>opens it on a phone]:::src --> T[guided STEADI tests<br/>timed up and go,<br/>chair stand, balance]:::step
  T --> SC[scored against<br/>CDC cutoffs]:::gate
  SC --> R[fall-risk<br/>summary]:::out
  R --> D[bring it to<br/>the doctor]:::out
  classDef src fill:#cfe8ff,stroke:#5b8fc7,color:#10223a
  classDef step fill:#e6dcff,stroke:#8a72d6,color:#221a3d
  classDef gate fill:#ffe08a,stroke:#c9a227,color:#3a2e05
  classDef out fill:#c9f0e3,stroke:#3f9e86,color:#0f3329
```

- 2nd of 285 projects at dsh hacks v2 (ai x healthcare)
- a screening aid, not a diagnosis

<img src="assets/vine-divider.svg" width="100%" alt="" />

<p align="center">
  <img src="assets/garden-footer.svg" width="100%" alt="a bed of blooming flowers" />
  <br />
  <sub>thanks for stopping by · aaronhanqin[at]gmail[dot]com</sub>
</p>
