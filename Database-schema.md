# Database schema
The following document contains information about how the project's database is structured.

## Models and relationships
### Users
//todo img

Both **users_extendeduser** and **users_userprofile** contain columns _is_zamawiany_, _is_employee_, _is_student_. 
(we are currently using -TODO- to get that data)

Information about which student belongs in what group is held in **records_record**.

Similarly, queue of each group is in table **records_queue**. Most important columns are:
* _student_id_ and _group_id_(foreign keys to ID of users_student and courses_group respectively)
* _priority_(self explanatory)
* _time_ (the queue order is obviously based on time - the earlier you enqueue, the higher position you are)

### Groups and Permissions

### Courses

### Polls

### Miscellaneous
## Triggers

## Views