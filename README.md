# Orientation

Orientation pages and end-of-orientation quizzes for AMEP, SEE and ESOL students.

| Page | Folder | Live link |
|---|---|---|
| St Leonards AMEP/SEE Orientation | `stlamepsee/` | https://gr8teachers.github.io/Orientation/stlamepsee/ |
| St Leonards ESOL/SEE Orientation | `stlesolsee/` | https://gr8teachers.github.io/Orientation/stlesolsee/ |
| St Leonards Quiz | `stlquiz/` | https://gr8teachers.github.io/Orientation/stlquiz/ |
| Campsie Quiz (AMEP only) | `Campsie/` | https://gr8teachers.github.io/Orientation/Campsie/ |

`St_Leonards/` was the old address of the St Leonards quiz. It sends students to `stlquiz/`, so old links and QR codes still work.

## Orientation pages

Teachers fill in the yellow boxes and send their class the link at the bottom of "Your class and teacher". The details are kept in the link itself, not on a server. Term dates change by themselves.

## Quizzes

Each quiz has one part per orientation section. Students must answer every question correctly, and when all parts are passed they see a badge with their name to screenshot for their teacher.

To edit questions, change the `SECTIONS` list in the quiz's `index.html`.
To add a campus, add a folder with its own `index.html`. Give each campus quiz its own storage key (`KEY` in the script) so progress doesn't mix between campuses.
