This is a list of test cases to do in order to check if the main functionalities of phpCollab are working and ther behavior expected is fulfilled.

**Task**
Expected behavior (description/what to check)

**Fresh installation**
Upload phpCollab in a new location, use the installer ( /installation/setup.php ), use a new empty database: phpCollab should install properly.

**Upgrade from 2.4 to 2.5**
Move your old phpCollab e.g. to phpcollab-old, upload the new version of phpCollab in the same location of your previous phpcollab, then copy your old settings.php file inside the new phpcollab/includes folder. Login as "admin", click on "Edit Settings", click "Save":
settings.php should contains the new parameters (check the new ones)

Click on "admin" > "Edit database" > upgrade the database

**Create project**

**Upload a file larger than 100 KB to the project**
You will get an error, as the default maximum filesize is set to 52 KB (unless you changed it)

**Create user**

**Send mail to user (select user, click mail icon)**
User receives a notification e-mail

**Add user to project team**
User receives a notification e-mail

**Create task and assign it to user**
* E-mail is displayed correctly (special chars such as éàöü€ / new lines) with the following clients:
* Outlook / Outlook Express
* Thunderbird (Windows / Linux)
* Gmail

**When one of these parameters is changed, User receives a notification e-mail**
* I am assigned to a new task.
* The status of one of my tasks changes.
* The priority of one of my tasks changes.
* The due date of one of my tasks changes.
* I am added to a project team.
* I am removed from a project team.
* A new post is made to a discussion.
* A new discussion topic was created.
* A task is added by a client.
* A linked content is added.

**Copy task**

**Create subtask**

**Popup jscalendar**
Quality control: special characters / accented letters show correctly?

**Admin > Edit settings > Save**
settings.php contains all the parameters (check the new ones)