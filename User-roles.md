Below is a short description of each user permission.

**Project Manager Administrator** - This user can create and manage other Project Managers. This is like a manager of a PMO (Project Management Office). They typically do not have any projects directly under them, they just manage the project managers.

**Project Manager Permissions** - This is the typical project manager role.

**User Permissions** - This is the role assigned to anyone who works on the project. Typically the development team. It is not a Project manager, Project Manager Administrator or a client user.

**Client User** - This role is for your clients. This role can access the project site only and can not access the developer side of phpCollab.

**Administrator** - User account that controls the configuration of the application.

## Profile Mapping
```
$profil = array(
    0 => "Administrator", 
    1 => "Project Manager", 
    2 => "User", 
    3 => "Client User", 
    4 => "Disabled", 
    5 => "Project Manager Administrator"
);
```