The following document contains information about how the project's database is structured. Feel free to edit it as you add new DBcontent or alter any of its existing parts. 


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
## Triggers and functions
All triggers are split into three versions:
* _dt() - performs function on old entity_id
* _it() - performs function on new entity_id
* _ut() - contains some logic whether run designated function on old, new or both entity_id


###What?
All four(twelve) triggers work the same way, only operating on different tables and views. First they delete every row in given table for given id, and then they reinsert rows fetching them from specified view. For example:

`DELETE FROM courses_studentpointsview csp WHERE csp.student_id = id;
INSERT INTO courses_studentpointsview
SELECT * FROM student_course_points_unmaterialized scp
WHERE scp.student_id = id;`

###When?

###Why?
no właśnie...



## Views