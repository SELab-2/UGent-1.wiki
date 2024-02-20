# Use Cases
All the use cases are listed here.
## All Use Cases
### User Management
* create teacher (admin)
* remove teacher (admin)
* create student (admin)
* remove student (admin)
* change information about teacher (admin)
* change information about student (admin)
### Subject
* create subject (teacher)
* remove subject (teacher)
* change subject (teacher)
* (un)subscribe to subject (student)
### Project
* create project (teacher)
* remove project (teacher)
* change project (teacher)
* change visibility (teacher)
* create group for project (teacher/student)
* submit project (student)
* join group (student)
## Details Use Cases
### User Management
| Title | create teacher (admin) |
| --- | --- |
| Description | A new teacher must be created in the system. |
| Pre-conditions | The admin is logged in. |
| Post-conditions | A new teacher has been added. |
| Actors | Admin |
| Normal flow | <ol>
<li>Admin chooses to create a new user</li>
<li>Admin fills in info of the new user </li>
<li>Admin fills in info of the new user </li>
<li>Admin fills in info of the new user </li>
</ol>
1. Admin chooses to create a new user 2. Admin fills in info of the new user 
3. Admin confirms user creation 
4. The system creates a new user 
5. The system creates an automatic message to the new user with an automatically generated password |
| Alternative flow | Admin does not confirm user creation: 
1. This will be aborted and returned to the previous screen. |

