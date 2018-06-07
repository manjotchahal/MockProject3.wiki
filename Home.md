### **Tasks:**
1. add "added" and "deleted" columns to servicehub models
   * alternate
     * add snapshot model to db with dummy data (date, roomCount, userCount, location (fk?)). Separate location table?
2. be able to return single/multiple snapshots through API
3. xUnit
4. Dockerize Project
5. Repository Pattern

--validations (good for now), testing for validation(ensure can't create bad models), design/architectural patterns, documentation 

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