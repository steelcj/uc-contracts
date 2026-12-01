## The lifecycle

```mermaid
flowchart TB
    TAKE["raw nodes created
          with other tools"]

    subgraph NODE["uc-node"]
        direction TB
        CREATE["create raw node
                using integrated tools"]
        RAW(["raw"])
        MAKE["secure raw nodes
              per contract"]
        SEC(["secured node
              connection"])
        CREATE --> RAW
        RAW --> MAKE
        MAKE --> SEC
    end

    INV[("candidate added to
          client inventory")]

    subgraph CTRL["uc-controller"]
        direction TB
        VERIFY(["verification"])
        ADMIT["05_admit
               confirm node
               meets contract"]
        ONBOARD["10_onboard
                 secure nodes
                 onboarded"]
        ONB(["onboarded"])
        NORM["20_normalize"]
        NOR(["normalized"])
        SPEC["30_specialize"]
        SPE(["specialized"])
        ADMIT --> ONBOARD
        ONBOARD --> ONB
        ONB --> NORM
        NORM --> NOR
        NOR --> SPEC
        SPEC --> SPE
    end

    REJ["rejected<br/>not fixed by either controller"]

    TAKE --> RAW
    SEC --> INV
    INV --> VERIFY
    VERIFY --> ADMIT
    MAKE -. "cannot be secured" .-> REJ
    ADMIT -. "contract not met" .-> REJ
    ONBOARD -. "not secure" .-> REJ
```

