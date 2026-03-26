# Ridiculous

The most over-engineered .NET code review system. 250+ agents, 5 workflows.

## One For All — Orchestration

```mermaid
graph LR
    OFA(("/one-for-all"))
    FR[Fractal]
    TR[Time-Travel]
    PE[Personality]
    DR[Democracy]
    META[Meta-Reviewer]
    R[mega-report.md]

    OFA -->|Phase 1| FR & TR & PE
    FR & TR & PE -->|Phase 2| DR
    DR -->|Phase 3| META --> R

    style OFA fill:#ff6b6b,color:#fff
    style R fill:#51cf66,color:#fff
    style META fill:#ffd43b,color:#333
```

## Fractal Review — 40-100 agents

```mermaid
graph LR
    FR(("/fractal-review"))
    L0[Architect<br/>L0: System]
    L1[Component<br/>L1: Class]
    L2[Molecular<br/>L2: Method]
    L3[Atomic<br/>L3: Line]
    KB[(dotnet KB)]

    FR --> L0 --> L1 --> L2 --> L3
    L0 & L1 & L2 & L3 -.-> KB
```

## Time-Travel Review — 6 agents

```mermaid
graph LR
    TR(("/time-travel-review"))
    AR[Archaeologist]
    HI[Historian]
    PO[Present Observer]
    PR[Prophet]
    SY[Synthesizer]

    TR --> AR & HI & PO
    AR & HI & PO --> PR
    PR --> SY
```

## Personality Review — 13 agents

```mermaid
graph LR
    PE(("/personality-review"))
    B1["Perfectionist<br/>Security<br/>Performance"]
    B2["Enterprise<br/>Startup<br/>Test<br/>Error"]
    B3["SOLID<br/>Minimalist<br/>Legacy<br/>Innovation"]
    MED[Mediator]

    PE --> B1 --> B2 --> B3 --> MED
```

## Democracy Review — 120+ agents

```mermaid
graph LR
    DR(("/democracy-review"))
    C["100 Citizens"]
    M[Moderator]
    CA[Campaigns]
    D[Debates]
    R[Referendum]
    SC[Supreme Court]

    DR --> C --> M --> CA --> D --> R --> SC

    style SC fill:#845ef7,color:#fff
```

## Shared .NET Knowledge Base

All agents reference:

```mermaid
graph LR
    KB[Shared KB]
    S[dotnet-security<br/>OWASP Top 10]
    P[dotnet-performance<br/>async, LINQ, EF Core]
    PA[dotnet-patterns<br/>SOLID, DI]
    A[dotnet-antipatterns<br/>god class, async void]

    KB --- S & P & PA & A
```
