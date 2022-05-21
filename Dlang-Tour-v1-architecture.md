```mermaid
graph LR
    U1[Tour User]
    U2[dlang.org User]

    subgraph domains
        D1[run.dlang.io]
        D2[tour.dlang.org]
        D3[dlang.org]
    end

    subgraph backend
        subgraph tour container
            F[vibe-d REST server & Diet templates + Angluar 1 frontend]
        end

        subgraph core-exec containers
            CE1[core-exec:dmd]
            CE2[core-exec:dmd-beta]
            CE3[core-exec:dmd-nightly]
            CE4[core-exec:ldc]
            CE5[core-exec:ldc-beta]
        end

        subgraph core-dreg container
            CD[core-dreg]
        end
    end

   
    U1 --> | visits | D1
    U1 --> | visits | D2
    U2 --> | visits | D3

    D1 --> | HTTP GET / | F
    D2 --> | HTTP GET / | F
    D3 --> | HTTP POST /api/v1 | F

    F --> | spawns docker container | CE1
    F --> | spawns docker container | CE2
    F --> | spawns docker container | CE3
    F --> | spawns docker container | CE4
    F --> | spawns docker container | CE5

    F --> | spawns docker container | CD
```