# School Access Control

This project decides who can see and change what in a school app, and proves that information never leaks between schools or users.

## The rules
- A parent only sees their own children.
- A teacher only sees their own classes.
- A teacher only sees their own students.
- The school office sees everything in its own school.
- A school never sees another school's data.
- Only teachers create homework, and only for their own classes.
- Only the school office adds or removes students and teachers.
- Messages are only seen by the parent and that teacher.

## Tools
TypeScript, Node.js and PostgreSQL.
