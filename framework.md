```mermaid
flowchart LR
    subgraph IV["Independent variable"]
        BESS[BESS use at Igiti Bar]
    end

    subgraph DV["Dependent variable"]
        EI[Economic impact]
    end

    subgraph INT["Intermediate variables"]
        GOV[Government]
        PRIV[Private sector]
        NGO[NGOs]
    end

    IV -->|influences| DV
    INT -.->|moderate / mediate| IV
    INT -.->|moderate / mediate| DV
```

```mermaid
flowchart TB
    subgraph Independent["Independent variable"]
        direction TB
        A[Independent variable]
        B[Battery backup system (BESS) use at Igiti Bar]
        C[Indicators: System capacity (kWh); Capital cost; O&M cost; Technology type; Load profile; Project lifetime]
        A --> B --> C
    end

    subgraph Dependent["Dependent variable"]
        direction TB
        D[Dependent variable]
        E[Economic impact]
        F[Indicators: Payback period; NPV/ROI; Cost savings; Revenue gains; Energy access]
        D --> E --> F
    end

    subgraph Intermediate["Intermediate variables"]
        G[Government: policy, tariffs, subsidies, regulation]
        H[Private sector: financing, tariffs, implementation]
        I[NGOs: funding, capacity building]
    end

    Independent -->|influences| Dependent
    Intermediate -.->|moderate / mediate| Independent
    Intermediate -.->|moderate / mediate| Dependent
```

```mermaid
flowchart TB
    IV[Independent variable: BESS use at Igiti Bar]
    IND_IV[Indicators: Capacity · Capital cost · O&M · Technology · Load profile · Lifetime]

    DV[Dependent variable: Economic impact]
    IND_DV[Indicators: Payback · NPV/ROI · Cost savings · Revenue · Energy access]

    INT[Intermediate: Government · Private sector · NGOs]

    IV --> IND_IV
    DV --> IND_DV
    IV -->|influences| DV
    INT -.->|moderate / mediate| IV
    INT -.->|moderate / mediate| DV
```
