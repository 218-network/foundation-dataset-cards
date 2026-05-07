# Dataset Card System Map

## Purpose

This graph maps dataset-card templates to future dataset release review.

## Mermaid Diagram

```mermaid
flowchart LR
    cards["foundation-dataset-cards<br/>published / scaffolded"]:::public
    privacy["Privacy and sanitation review"]:::workflow
    hfIndex["foundation-huggingface-index"]:::public
    dataset["Future HF dataset<br/>planned then released"]:::release

    cards --> privacy
    hfIndex --> privacy
    privacy --> dataset

    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- Dataset cards prepare review but do not publish data.
- Privacy and sanitation gates are required.

## Boundary Notes

- Raw private data, exact sensitive locations, student/donor data, and telemetry are excluded.
- Planned datasets remain planned.

## Follow-Up Actions

- Add sanitation records before release.
- Keep dataset index synchronized with HF index.
