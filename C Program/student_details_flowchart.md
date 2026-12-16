#Using ARRAY STUDENTS INFORMATION - FLOWCHART


```mermaid
flowchart TD
    A([Start]) --> B[/Input number of students/]
    B --> C[Set i = 1]
    C --> D{i <= number of students?}
    D -- Yes --> E[/Input name, department, roll number, semester, and year/]
    E --> F[/Display student details/]
    F --> G[i = i + 1]
    G --> D
    D -- No --> H([End])
```