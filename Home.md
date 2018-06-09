### **Tasks:**
1. add "added" and "deleted" columns to servicehub models
2. add snapshot model to db with dummy data (date, roomCount, userCount, location (fk?)). Separate location table?
2. snapshot model in db
   * date stored as m-d-yyyy, truncate time?
2. Validations on parameters passed in to endpoints
   * date is formatted as m-d-yyyy (already checked for in route)
   * date/startDate >= earliest date in db
   * endDate >= startDate
   * if location not in db, give error or return all locations?
3. Way to return snapshots based on different periods: daily, weekly, etc.
4.

1. xUnit Testing (model validations, controllers)
3. Documentation
2. Dockerize Project
4. Push to repo with user story ids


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