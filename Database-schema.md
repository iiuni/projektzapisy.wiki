The following document contains information about how the project's database is structured. Feel free to edit it as you add new DBcontent or alter any of its existing parts. 

***

## Users
![](http://i.imgur.com/VpKxKJU.png)

Both **users_extendeduser** and **users_userprofile** contain columns _is_zamawiany_, _is_employee_, _is_student_. 
(we are currently using **users_userprofile** to get that data)

Information about which student belongs in what group is held in **records_record**.

Similarly, queue of each group is in table **records_queue**. Most important columns are:
* _student_id_ and _group_id_(foreign keys to ID of users_student and courses_group respectively)
* _priority_(self explanatory)
* _time_ (the queue order is obviously based on time - the earlier you enqueue, the higher position you are)

## Groups and Permissions
![](http://i.imgur.com/rCE5GyW.png)

We currently have only three groups:
* Opiekun studiów zamawianych
* Sekretariat
* Tutorzy

Please note that the permissions are used **to distinct responsibilities between each group in _admin panel_**(or add specific permission to specific user like _pkanarek_). Student accounts are not applicable for this area of application, as you do not have access to admin panel as a student.

Security rules about students(rules like: you can add yourself to a course group, but not remove another student from it) are somewhere else.

## Courses
![](http://i.imgur.com/Dm9fgmi.png)

Main entities here are **courses_course** - which corresponds to many editions of the same course and **courses_courseentity** - which has generic course information. Think of it as courses_course holds Algebra 2016, Algebra 2015, etc. and courses_courseentity is just generic Algebra

## Polls
We have three types of questions:

####Single choice
![](http://i.imgur.com/DIW9HHQ.png)
####Multiple choice
![](http://i.imgur.com/G9NgRLj.png)
####Open choice
![](http://i.imgur.com/IKTcvhO.png)

###How the poll is created?

Poll is created by predefined template, one of those:

![](http://i.imgur.com/BnflYjK.png)

the linking looks like:

![](http://i.imgur.com/eBNqwEX.png)

For example:
* We want to create a poll for 'Algebra 2016'
* Using a template 'Wykład' it automatically generates us a section with few basic questions
* Given user provides a valid ticket, he can vote on his polls
* If he does so, we remember only the answers in saved_ticked(and the questions can be fetched easily, since answer is linked to a question)

The poll has OneToMany relationship with saved_ticket so we can get all the answers with following schema:

![](http://i.imgur.com/XReQN0E.png)

###How the unique poll fetches its questions?

![](http://i.imgur.com/cOrd5By.png)

## Scheduled Events
![](http://i.imgur.com/GHmFPPE.png)


***

## Triggers and functions
All triggers are split into three versions:
* _dt() performs function on DELETE
* _it() performs function on INSERT
* _ut() performs function on UPDATE

###What?
All triggers work the same way, only operating on different tables and views. First they delete every row in given table for given id, and then they reinsert rows fetching them from specified view. For example:

`DELETE FROM courses_studentpointsview csp WHERE csp.student_id = id;`

`INSERT INTO courses_studentpointsview
SELECT * FROM student_course_points_unmaterialized scp
WHERE scp.student_id = id;`

###When?
Whenever an DELETE, INSERT or UPDATE occurs on **courses_semester** OR **courses_pointsofcourseentities** a trigger is executed(after the action)

It also seems that half of the triggers aren't used anywhere.

###Why?
After a brief look into both views(users_openingtimesview_unmaterialized and student_course_points_unmaterialized) the logic behind seems to be like this:

Whenever you change something about the semester we have to recalculate opening times for each student. It is done by "calculating" it on the view.

Similarly, whenever you change data in courses_pointsofcourseenetities, every student that had something to do with edited course must have his points recalculated.