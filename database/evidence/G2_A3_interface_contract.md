# GiveTrack – Interface contract between engines
| Call | Inputs | Output | Error cases |
|---|---|---|---|
| E3→E2 POST /api/allocations | donationId, beneficiaryId, adminId (optional), amount, purpose, status (default ALLOCATED) | 201 with allocation | 400 VALIDATION_ERROR: amount <= 0, empty purpose, unknown donation/beneficiary/admin, amount above balance. 500 DB_ERROR |
| E3→E2 PUT /api/allocations | allocationId, status | 200 with allocation | 400: missing fields, unknown allocation, reactivating a cancelled one. 500 DB_ERROR |
| E3→E2 GET /api/allocations | id, donationId or q | 200 with record(s) | 404 NOT_FOUND, 400 INVALID_ID |
| E2→E1 createAllocation (JDBC) | same values plus current user id | new allocation_id and one audit_log row | SQLException or IllegalArgumentException; full rollback |
| E2→E1 getRemainingBalance | donationId | amount minus non-cancelled allocations | Donation does not exist |
