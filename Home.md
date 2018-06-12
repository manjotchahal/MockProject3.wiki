### **Tasks:**
1. Add "created" and "deleted" columns to servicehub models 
   * (done) but see if works properly
2. Set up mock servicehub db / APIs while we don't have access??..
3. Take in data from servicehub APIs as (library models then map to?) context models to store in db
   * have to set fk relationships using navigation properties when reading in data to store
   * poll once a day at 12:00 am to create new daily snapshot for db
     * using joins, add new user/room with "added date" if doesn't exist in own db or add "deleted date" if no longer in servicehub data if "deleted date" not already set
   * cut down extra fields in models to store in db? don't need things like address, gender, etc...
4. Snapshot model in db
   * store date as m-d-yyyy & truncate time?
   * only supports current data from the time access is given. no historical data
   * location as fk? / separate location table?
5. Mock snapshots table in db too?
   * provide mock data to have more populated charts
6. Validations on parameters passed in to endpoints
   * date is formatted as m-d-yyyy (already checked for in route)
   * date/startDate >= earliest date in db
   * endDate >= startDate
   * if location not in db, give error or return all locations?
7. Fix/update services
   * fix both snapshotsrange services to return list of snapshots 
   * service should check snapshots db first to see if snapshot exists instead of having to recompute counts/create snapshot
   * separate repeated actions like valid input check & compute counts into own methods
8. Way to return snapshots based on different periods: daily, weekly, etc.
9. xUnit Testing (model validations, controllers)
10. Documentation
11. Dockerize Project
12. Push to repo with user story ids


***
### **Pivotal Tracker stories**  
**.Data**
1. access servicehub services
   * for now, use own dummy data
2. refresh on data update
   * when interface makes request, poll data from servicehub to update local storage
        * take current snapshot at this point too?
3. local data cache
   * store entire servicehub data? partial? only snapshots?

**.Library**
1. library model should specify rooms, users & batches
   * do we need to keep track of all of this?...
        * potentially add in later, for now just have snapshot library model

**.Api**
1. provide access to batch, room & user data
   * not needed by forecast interface... but add if required
2. provide levels of occupancy with filters by skill, gender & location
   * also not needed by forecast interface... but add if required