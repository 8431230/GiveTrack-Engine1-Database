# GiveTrack – Derived balance and transaction boundary
## B1: balance is derived, never stored
```sql
SELECT d.donation_id,
       d.amount - COALESCE(SUM(CASE WHEN a.status <> 'CANCELLED' THEN a.amount END),0) AS remaining
FROM donation d LEFT JOIN allocation a ON a.donation_id = d.donation_id
GROUP BY d.donation_id, d.amount;
```
PENDING counts because the money is already reserved.
## B2: what must succeed or fail together
Lock donation row, check balance, insert allocation, insert audit row.
Why: without the lock two users can spend the same money. Without one transaction an allocation can exist with no audit record.
