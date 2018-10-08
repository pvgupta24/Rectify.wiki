* Users

Attr Name | Constraints
----- | ----- |
_id | user_id
user_id |
first_name |
last_name |
email |
password |
score | default = 0
time | default = 0

* Submissions

Attr Name | Constraints
----- | ----- |
_id | user_id + "_" + problem_id
problem_id |
problem_name |
user_id | 
code |
timestamp |

* Hacks

Attr Name | Constraints
----- | ----- |
user_id |
problem_id |
opponent_id | 