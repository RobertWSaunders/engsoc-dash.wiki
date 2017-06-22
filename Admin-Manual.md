The Dash was built to adhere EngSoc's rules and regulations, including policies regarding hiring and interviewing. It relies on the presence of an Admin (usually held by EngSoc's Director of HR) in order to manually verify the contents of materials requesting to be posted. In order to carry out this job effectively, it is highly recommended the Admin has a good working knowledge of the system, its terminology, and capabilities.

Because of the extensiveness of the Dash system, only non-obvious elements have been outlined in this document.

# Models
These object 'models' (Rails terminology) are designed, specified, and recommended to be utilized as the following.

## Users
The User model keeps track of the current user of the system. The user's profile information (such as gender, faculty, specialization) is part of the User model.
### Permissions
There are 3 distinct permission levels, that are either granted directly from the User model, or is granted indirectly through the user's association with an organization's particular type of job.
#### Student
* Anyone that can be authenticated through Queen's SSO
* Most basic level of Dash access
* Can apply to job postings, can edit profiles, can hold any job they are hired for
* Can submit for the creation of a new organization
#### Manager
* A student which belongs to an organization, that holds a job with a 'management' role
* An organization must have at least 1 manager
* A management level role can only be created by an Admin
* Has all the privileges as the student, as well as the following, for any organizations they have 'management' access:
* Can create / edit job postings to be approved, review job applications for postings, schedule interviews for job applicants, hire or decline job applicants, close job postings, edit organization details
#### Admin
* A student which belongs to Engineering Society Director Team, which holds the only job with an 'admin' role (usually Director of HR) OR users with 'innate' admin access (only system authors)
* Has all the privileges as a student, as well as manager privileges for all organizations, as well as the following:
* Can approve job postings submitted by managers
* Has read/write access to everything on the system (ie. User profile information)

_As a general rule of thumb, it is recommended to minimize the number of managers and admins, in order to minimize potential actions of malevolent intent_

## Organizations
The Organization model describes any and all organizations that are part of EngSoc, including the very own EngSoc Director Team. An organization has many users, and many jobs (jobs are deleted upon deletion of the organization).

### Department
These are the following departments that an organization can be filled under:
> :conferences, :design_teams, :services, :clubs, :events, :communications, :internal_affairs, :academics, :community_outreach, :science_formal, :first_year, :orientation_week, :human_resources, :professional_development, :finance, :information_technology, :engineering_review_board, :directors

An organization can only be part of one department. If an organization can fit into one or more departments, it is recommended to choose the most descriptive and suitable department.

### Status
An organization can be _waiting approval_, _active_, or _archived_. When a user submits a request to create a new organization, it will be _waiting approval_, in which if the Admin approves it, it will become _active_. If it appears the organization is no longer active, it can be _archived_ at the discretion of the Admin. Only managers of _active_ organizations can perform actions on the system.

## Job
A job belongs to an organization, and a job can have one or many users. A job has positions (that users are part of), that are deleted if a job is deleted. A job has one job posting (also deleted if its job is deleted).

### Job Type
There are 3 available job types, _volunteer_, _part time_, and _full time_. Keep in mind that these are only superficial labels on the current system (no deeper integration or distinction on how they are handled).