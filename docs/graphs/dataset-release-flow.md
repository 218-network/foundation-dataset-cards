# Dataset Release Flow

## Purpose

This graph defines the public dataset release path.

## Mermaid Diagram

```mermaid
flowchart LR
    planned["Dataset name<br/>planned"]:::workflow
    card["Dataset card<br/>scaffolded"]:::public
    sanitation["Privacy / sanitation / license review"]:::workflow
    hfDataset["Public HF dataset"]:::release
    released["released"]:::release

    planned --> card --> sanitation --> hfDataset --> released

    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- A planned name and card template do not release a dataset.
- Public HF dataset URL plus review evidence is required.

## Boundary Notes

- No private records or raw data are exposed.
- No sanitation outcome claim without evidence.

## Follow-Up Actions

- Store release notes and takedown path.
- Cross-link GitHub and HF after release.
