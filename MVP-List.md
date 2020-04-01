Given DonorsChoose.org's similarities with Kickstarter in terms of features and design, the MVP list is based on the latter's recommended set.<br/>

Please note that this document references two different types of users: **teachers** and **visitors**.  Only teachers are allowed to create projects and must have an account, whereas  visitors are any user (or donor) who is not a teacher.

### 1. Initial Setup and Seeding (Mon, 4/6/2020, 1 Day)
* Host on Heroku
* Generate initial sample of seed data for schema<br/>
Note: I plan to seed only a few rows for each table to have something to work with and augment from the start.  For the final project, I've found databases of charities & schools to use actual data, and libraries/packages to generate randomized user information.
* Create template Rails models with associations only, no methods yet

### 2. Projects (Wed, 4/8/2020, 2 Days)
* Projects display necessary info (e.g. author, description and itemized cost list)
* Projects show goal, progress towards goal, and number of donors
* Projects show number of days to expiration <br/>
Note: I plan to generate a randomized number, and then add to the current date to avoid showing old dates.  I will remove this element if it becomes too complicated, since it's not a critical feature.
* Projects show activity timeline of donations and comments
* Projects have a form for creation by teachers (to be addressed in conjunction with #3 below)
* [Heavy CSS Styling anticipated; will do minimum of setting up containers first, and finalize styling at end of project]

### 3. User Account Management (Thurs, 4/9/2019, 1 Day)
* Teachers can create an account and must select their associated school
* Teachers cannot create a project without signing in
* Visitors can view projects without signing in
* Visitors can back projects without signing in (i.e. as guests)

### 4. Donating to Projects (Fri, 4/10/2019, 1 Day)
* Visitors do not need to sign in to donate to a project, but must submit e-mail address
* Visitors can donate anonymously with any username
* Visitors can include a comment to donate
* If donation is not anonymous, it shows up on the project's respective activity timeline

### _X. Weekend Time to Catch Up (Sun, 4/12/2019, 2 Days)_
* Contingency time to catch up on progress, as I anticipate that the Projects MVP will take longer than 2 days
* Streamline or DRY up code where necessary
* Start to experiment with CSS of created MVP's

### 5. Search and Categories (Mon, 4/13/2019, 1 Day)
* Visitors can search by school, teacher, topics or location
Note: Unlike other sites, DonorsChoose.org does not have a search bar that appears in the top nav.  Instead, there is a button that takes visitors to a robust search page.

### 6. Location Detection (Tues, 4/14/2019, 1 Day)
* If a location is detected, shows three charities closest to the user's location<br/>

### 7. Favorites and Responses (Wed, 4/15/2019, 1 Day)
* Visitors can follow their favorite charities by submitting their e-mails (but it does not create an account)
* Teachers can respond to donations on project activity timeline


***
Not MVP's, but need to make sure I account time for...

### X. Homepage (Thurs, 4/16/2019, 1 Day)

### X. Final CSS Styling (Fri, 4/17/2019, 1 Day)
* Responsive
* Consistent color palette, fonts and sizing