```mermaid
flowchart TD
    %% 1. LOCAL COLLECTION & INGESTION (EPIC 1)
    subgraph S1["1. Local Collection & Ingestion (Epic 1)"]
        LocalData["Local Ad-Hoc Storage<br/>(Hard drives, Blu-ray, NAS)<br/>~100TB Batches / ~1PB/year"]
        Package["Package Images<br/>(.tar or .tfrecord)"]
        TransferSelect{"Select Transfer Method"}
        STS["GCP Storage Transfer Service (STS)<br/>(Preferred Managed Path)"]
        RCloneVM["Compute Engine Cloud VM<br/>(rclone in detached tmux session)"]
        LZ[("Landing Zone Bucket<br/>gs://landing-zone-{center}<br/>(Quarantine / Upload-Only)")]
        TTL90["Lifecycle Rule:<br/>90-Day Auto-Delete TTL"]

        LocalData --> Package
        Package --> TransferSelect
        TransferSelect -->|Primary| STS
        TransferSelect -->|Workstation Fallback| RCloneVM
        STS --> LZ
        RCloneVM --> LZ
        LZ --- TTL90
    end

    %% 2. REVIEW, PROMOTION & DELTA UPDATES (EPIC 2)
    subgraph S2["2. Governance, Review & Promotion (Epic 2)"]
        DMReview{"Data Manager Gate<br/>& Review Checklist"}
        Checklist["Checklist Requirements:<br/>1. Lowercase with _ or - (no spaces)<br/>2. ISO 19115 XML at root of dataset<br/>3. Confirmed PoC Email & InPort ID"]
        Official[("Official Governed Storage<br/>gs://official-{center}<br/>(Object Versioning Enabled)")]
        DeltaForm["Google Form<br/>(Delta Update Request)"]
        DeltaMerge["Delta Merge Execution<br/>(STS / rclone copy)"]

        Checklist -.-> DMReview
        LZ --> DMReview
        DMReview -->|Promote Approved Survey| Official
        DeltaForm -.-> DeltaMerge
        LZ --> DeltaMerge
        DeltaMerge -->|Merge New Configs/Files| Official
    end

    %% 3. TWO-TRACK ML WORKSPACE & PROVENANCE (EPIC 3)
    subgraph S3["3. ML Workflows & Provenance (Epic 3)"]
        Airflow["Airflow ML Pipeline<br/>& GPU Workflows"]
        Sandbox[("ML Sandbox Bucket<br/>gs://ml-sandbox/{user_email}/<br/>(GCP Managed Folders)")]
        TTL30["Lifecycle Rule:<br/>30-Day Auto-Delete TTL"]

        Official -->|Track 1: Immutable Production Configs & Imagery| Airflow
        Sandbox -->|Track 2: Ad-Hoc R&D / Ablation Studies| Airflow
        Sandbox --- TTL30

        subgraph MLOutputs["gs://ml-outputs/ (Write: Airflow SA Only)"]
            Airflow --> UUID["Run UUID Directory: gs://ml-outputs/{UUID}/"]
            UUID --> InputSnap["inputs_snapshot/<br/>(Frozen manifest/config copy)"]
            UUID --> Results["results/<br/>(Output data & predictions)"]
            UUID --> Receipt["receipt.json<br/>(timestamp, submitted_by, run_id)"]
        end
    end

    %% 4. FUTURE ARCHIVAL INITIATIVE (EPIC 4)
    subgraph S4["4. Long-Term Archival (Epic 4 - Backlog)"]
        Sweeper["Metadata Sweeper Script<br/>(Crawls root ISO 19115 XML files)"]
        Labels["Apply Native GCP Labels<br/>(inport_id, poc_email)"]
        Coldline[("GCP Coldline Storage Tier<br/>(Triggered if unaccessed for 2+ years)")]

        Official --> Sweeper
        Sweeper --> Labels
        Labels --> Coldline
    end

    %% STYLING
    classDef storage fill:#e8f0fe,stroke:#1a73e8,stroke-width:2px,color:#1f2937;
    classDef tempStorage fill:#fef7e0,stroke:#f9ab00,stroke-width:2px,color:#1f2937;
    classDef proc fill:#e6f4ea,stroke:#137333,stroke-width:1.5px,color:#1f2937;
    classDef rule fill:#fce8e6,stroke:#c5221f,stroke-dasharray: 4 4,color:#1f2937;

    class Official,MLOutputs storage;
    class LZ,Sandbox tempStorage;
    class STS,RCloneVM,Airflow,Sweeper,DeltaMerge,UUID proc;
    class TTL90,TTL30,Checklist,Labels rule;

```
