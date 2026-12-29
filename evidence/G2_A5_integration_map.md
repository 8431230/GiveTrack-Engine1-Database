# GiveTrack – Integration Map v2 (also the final map)
| Element | Real file | Engine |
|---|---|---|
| Schema | database/schema.sql | 1 |
| Balance and report queries | database/select_queries.sql | 1 |
| Allocation rules and transaction | src/main/java/com/givetrack/service/AllocationService.java (fixed copy: fixes/AllocationService.java) | 2 |
| Audit writer | src/main/java/com/givetrack/dao/AuditLogDAO.java | 2 |
| Allocation API | src/main/java/com/givetrack/servlet/AllocationServlet.java | 3 |
| Login and roles | src/main/java/com/givetrack/filter/SecurityFilter.java | 3 |
| Pages | src/main/webapp/dashboard.html, js/app.js | 3 |

Paths under src/ are in the team application folder.
