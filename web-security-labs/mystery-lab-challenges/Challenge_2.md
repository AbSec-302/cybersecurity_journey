## Mystery La b Challenge #2 — SQL Injection (known category, vulnerability details hidden)

- **What I did:** Full UNION-based SQLi chain from scratch — column count, string compatable column, DB fingerprinting (PostgreSQL), 
   information_schema enumeration (tables, then columns), final concatenated extraction. 

- **Key concept confirmed:** The 5-stage SQLi attack methodology is now internalized well enough to execute end-to-end without
   lab-specific hand-holding, even with no visibility into the exact flaw beforehand.
