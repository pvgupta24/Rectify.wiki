```json
db.Problems.insert(
    {
        "_id": "1",
        "problem_id": "1",
        "problem_name": "Is MJ10 a Noob Maintainer?",
        "problem statement": "Is MJ10 a Noob Maintainer?",
        "problem_constraints": "None",
        "time_constraint": "5",//sec
        "memory_constraint": "1",//MB
        "correct_code": "#include <iostream> \n using namespace std; int main () {int n; cin >> n; cout << \"no\" <<endl;return 0;}"
    }
);

db.Testcases.insert(
    {
        "problem_id": "1", 
        "input_data": "1 2",
        "output_data": "yes",
        "time_limit": "5" 
    }
);

db.SystemTests.insert(
    {
        "problem_id": "1", 
        "input_data": "1 2",
        "output_data": "yessss",
        "time_limit": "5" 
    }
);

```