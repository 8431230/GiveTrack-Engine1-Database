# GiveTrack – Allocation workflow and complexity
```mermaid
flowchart TD
  A[Request] --> B{amount > 0 and purpose given?}
  B -- No --> X[Reject]
  B -- Yes --> C[Start transaction]
  C --> D[Lock donation row: SELECT FOR UPDATE]
  D --> E{donation, beneficiary, admin exist?}
  E -- No --> R[Rollback]
  E -- Yes --> F[Sum non-cancelled allocations]
  F --> G{amount <= balance?}
  G -- No --> R
  G -- Yes --> H[Insert allocation]
  H --> I[Insert audit row]
  I -- error --> R
  I -- ok --> J[Commit]
```
Complexity: n = allocation rows, k = allocations of one donation. Lookups by key are O(log n). The balance sum uses the donation_id foreign key index, so one allocation request is O(log n + k). Requests on the same donation wait for each other; different donations are locked separately.
