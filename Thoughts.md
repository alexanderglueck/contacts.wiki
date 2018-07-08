# Single vs Multi Database Tenancy
## Single
### Pros
- less databases to manage
- single user instances are do not clutter up the database
- fetching all users does not require to reconnect to multiple databases
- easy migrations. no need to migrate multiple servers
### Cons
- external packages have to be adapted to use the team_id when querying
- only possible to use unique constraints in combination with the team_id
- harder to backup exactly one tenant
- can not move one large tenant on their own server
- possibility of showing one tenants database to another tenant

## Multi
### Pros
- no need to change external packages
- unique constraints are possible
- easy to back up one tenant since everything is within one database
- move large tenants to their own server 
- cant show another tenants data to another tenant
### Cons
- more databases to manage
- single user instances clutter up the database
- fetching all users requires to connect to all databases
- migrations are more difficult