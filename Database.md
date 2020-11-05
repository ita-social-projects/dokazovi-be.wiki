 # Database Diagram
![Database diagram](https://user-images.githubusercontent.com/12609876/98105481-bd08c000-1ea0-11eb-919c-ee3016d667ac.png)

***

 # Tables General Description

### Entities tables
**users** - system users

**roles** - users roles, actual roles list: superadmin, admin, doctor, trusted_doctor

**directions** - medical branches such as Cardiology, Neurology, Pediatrics, etc. Used by both tables **users** and **posts**.

**sources** - additional assets for **users** and **posts** such as video, images, etc. Used by both tables **users** and **posts**.

**institutions** - medical institutions of doctors(**users**), e.g. hospital, clinic or university.

**regions** - the **institutions** location.

**posts** - publications with all provided information posted by doctors.

**post_types** - types of the publications(**posts**) - article, video, etc.

**tags** - keywords for **posts**

***
### Intermediate tables

These tables reflect many-to-many relationship between tables. E.g, **roles_users** reflects **roles** and **users** tables relationship.

**roles_users** - stores user's role(s)

**users_institutions** - stores the institutions where users are working, user can have several institutions, but one of them should be primary.

**user_directions** - stores doctor's specialization(s).

**user_sources** - stores users asset(s), e.g profile avatar.

**post_sources** - stores posts assets such as images or video URL.

**post_tags** - stores posts tags.

**post_directions** - stores posts specialization(s).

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
