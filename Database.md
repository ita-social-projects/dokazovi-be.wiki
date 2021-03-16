 # Database Diagram
![Database diagram](https://i.imgur.com/ERTzgeD.png)

***

 # Tables General Description

### Entities tables
**users** - system users

**roles** - users roles.

**directions** - medical branches such as Cardiology, Neurology, Pediatrics, etc. Used by both tables **users** and **posts**.

**sources** - additional assets for **users** and **posts** such as video, images, etc. Used by both tables **users** and **posts**.

**institutions** - medical institutions of doctors(**users**), e.g. hospital, clinic or university.

**cities** - the **institutions** location.

**regions** - areas where **cities** are located

**posts** - publications with all provided information posted by doctors.

**post_types** - types of the publications(**posts**) - article, video, etc.

**tags** - keywords for **posts**

***
 # Installation local DB with pgAdmin4

**1. Create DataBase "dokazovi"**

<img src="https://user-images.githubusercontent.com/64385988/98242250-d7ac6900-1f74-11eb-9ab2-a39a36191670.png" width="500" height="300">
 
**2. Create Login/Group Role**
  * General - Name: "dokazovi"
  * Definition - Password: enter password to DB
  * Privileges - Can login: "Yes"

<img src="https://user-images.githubusercontent.com/64385988/98242267-dc711d00-1f74-11eb-8e90-44ee882ad8c1.png" width="500" height="300">

**Done!**
