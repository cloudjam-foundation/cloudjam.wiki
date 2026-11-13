
# 2 Weeks
## UI-Enhancements
### Jam section
- [ ] Persisted game
- [ ] Improved structuring to make it easier to points, assets, etc.

## Sample Challenges
- [ ] Simple challenges
- [ ] More complex challenges
- [ ] Fix issues & unintuitive behaviour that arise when testing challenges
      - [ ] Permissions issue
      - [ ] Make more intuitive

## Hall of Fame
- [ ] Decide exactly what it shows
- [ ] Global leaderboard
- [ ] Tournament listing
- [ ] User stats
- [ ] Occasional updating (I.e. 15 mins & after a tournament ends, etc.)

## User Registration
- [ ] Send invite code with email

# Longer-term

## Providers
- [ ] External agent as provider runner (AWS Agent, GCP Agent) - Central CJ server, GRPC connected provider instance that runs challenges & persists
- [ ] Add support for a Kubernetes provider (To test that interface works as expected)
- [ ] Verify platform doesn't care what kind of providers there are

## Challenges
- [ ] Multi-step challenges

## Notifications & Alerting
- [ ] Cost
- [ ] New accounts
- [ ] Logins
- [ ] Errors & Warnings
- [ ] Scoring events(?)

## Database
- [ ] Enhance to support tenant-check (Removes additional call when querying resource to ensure that the tenant can be viewed by the user)
### OLAP
- [ ] Do we want to continue using this strucutre?
- [ ] Do we want to continue using this database?
- [ ] OLAP might have scaling & speed concerns?
- [ ] Move to LakeDB, Clickhouse or DuckDB?

## Federation
- [ ] CloudJam instances can federate with eachother (Or the central instance)
- [ ] CloudJam instance owners can approve & deny federation requests