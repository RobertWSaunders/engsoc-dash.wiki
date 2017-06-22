The Dash was built to adhere EngSoc's rules and regulations, including policies regarding hiring and interviewing. It relies on the presence of an Admin (usually held by EngSoc's Director of HR) in order to manually verify the contents of materials requesting to be posted. In order to carry out this job effectively, it is highly recommended the Admin has a good working knowledge of the system, its terminology, and capabilities.

# Models
These object 'models' (Rails terminology) are designed, specified, and recommended to be used as the following.

## Users
The User model keeps track of the current user of the system. The user's profile information (such as gender, faculty, specialization) is part of the User model.
### Permissions
There are 3 distinct permission levels, that are either granted directly from the User model, or is granted indirectly through the user's association with an organization's particular type of job.
#### Student
* Most basic level of Dash access