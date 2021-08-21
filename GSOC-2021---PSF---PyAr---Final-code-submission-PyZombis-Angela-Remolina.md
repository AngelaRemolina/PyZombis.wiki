# Final Code Submission
Hello to all readers! My name is Angela Remolina, I took part of GSOC 2021 with the organization: **Python Software Foundation** and the suborganization **Python Argentina**. This document has the records of everything that was accomplished by me during Google Summer of Code 2021 for the PyZombis project.

## What was proposed
I proposed two milestones to improve the PyZombis course that were mostly accomplished.
1. Build a Brython module from Runestone (that is the main tool to build the PyZombis course) that would help to implement advance exercises, such as GUI exercises, games and more.
2. Enhance the frontend and the UX/UI in general.

## What was done
From what was originally proposed I accomplished:
### From the [first milestone](https://github.com/angelasofiaremolinagutierrez/PyZombis/milestone/1?closed=1)
* The Brython module was built from Runestone, that is why I had to make my own [Runestone fork](https://github.com/angelasofiaremolinagutierrez/RunestoneComponents) and change the requirements in PyZombis to my fork. Here is the [commit](https://github.com/PyAr/PyZombis/commit/81f88f1dfd05bc0812fab1135421fd2003b7a37d#diff-4d7c51b1efe9043e44439a949dfd92e5827321b34082903477fd04876edb7552).
* Inside this fork I made the whole brython module.
    * This JavaScript class: [activecode_brython.js](https://github.com/angelasofiaremolinagutierrez/RunestoneComponents/blob/master/runestone/activecode/js/activecode_brython.js) was created to function as an activecode directive.
    * These [other files](https://github.com/angelasofiaremolinagutierrez/RunestoneComponents/commit/b44d136733bea368d41c894f649cba944bda9734) were edited to get the previous class to work.
    * A console was added to this brython so outputs were visible onscreen. [First commit to this update](https://github.com/angelasofiaremolinagutierrez/RunestoneComponents/commit/18c0d8803f02fb1558c83447e90e5bb7bdddb1be)
    * The next upcoming commits after that one were updates on the styling of these components.
* I wanted this module to be accepted into Runestone so PyZombis wouldn't have to use my fork as a requirement reference so I opened a PR proposing the final Brython module and to this date is still opened. Here is the [PR](https://github.com/RunestoneInteractive/RunestoneComponents/pull/1208).

### From the [second milestone](https://github.com/angelasofiaremolinagutierrez/PyZombis/milestone/2?closed=1)
* Instead of showing only code blocks that explains what to do, and interactive interpreter was implemented so students could use it:
this is the [PR](https://github.com/PyAr/PyZombis/pull/125/files).

* I deleted repeated content, added some new one and fixed some problems on the matter of images, tables, static code, and titles. 
Here are some commits refering to this task:
 - HTML styling for lecture TWP30: [commit](https://github.com/PyAr/PyZombis/pull/128/commits/b73a8de047da265a65e952d8ea4c22311afb1f2a)
 - Table from lecture TWP10: [commit](https://github.com/PyAr/PyZombis/pull/129/commits/7ec494ba8f7cb4a8d0d2d72ee36a474eaa748f28)
 - Change code screenshot to codeblock from lecture TWP38: [commit](https://github.com/PyAr/PyZombis/pull/129/commits/97383f14a26a0159698c6fe2fde49b37b5555438#diff-2103045e5e9cb0c6b9785d3241a7fceb75d46278f41ac21d2507aba60e8964d6)
 - There are more examples of these changes in other lectures.

* I divided all lectures in the course into smaller sublectures. That way, when a student enters a lecture is not overwhelmed by a lot of content.
Here is an example of lecture TWP56 that was divided into 3 sublectures: [commit](https://github.com/PyAr/PyZombis/commit/64441effd26f91b5e6dbfec22a3e7bfdb80785b3). 
This same procedure was done with all lectures of the course.

## What was left to do
* Some of the advance lectures still have code screenshots instead of interactive content. For instance, the lecture of databases: `TWP42: Bases de datos` that I was in charged of could not be concluded.

I tried 3 alternatives to refactor this lecture ([1](https://github.com/PyAr/PyZombis/pull/171), [2](https://github.com/PyAr/PyZombis/pull/184) and [3](https://github.com/PyAr/PyZombis/pull/185)) but I ran out of time to fix it, however I left an issue with detail information of what was attempted to do. That way a future collaborator of PyZombis will be able to continue my work. Here is the [issue](https://github.com/PyAr/PyZombis/issues/193).

## General summary

* Contrubution directly to PyZombis: [commit history](https://github.com/PyAr/PyZombis/commits?author=angelasofiaremolinagutierrez).
* Contribution from Runestone to PyZombis: [commit history](https://github.com/angelasofiaremolinagutierrez/RunestoneComponents/commits?author=angelasofiaremolinagutierrez&before=3f27c9735e30506c6301742e51ca3d24dc5c516b+35).
* Here is my weekly blog for Python where I tracked week by week the advances and changes I was making: [My blog](https://blogs.python-gsoc.org/en/angelaremolinas-blog/)


### Git log table to PyZombis master:

| Commit   | Date       | Summary                                            | Stats                                              |
| -------- | ---------- | -------------------------------------------------- | -------------------------------------------------- | 
| 8957eeff | 2021-08-15 | Merge branch 'PyAr:master' into quiz-numeration    |
| 6b85f1cd | 2021-08-15 | test Q14->Q13                                      | 1 file changed, 6 insertions(+), 6 deletions(-)
| f6689be8 | 2021-08-15 | test Q13->Q12                                      | 1 file changed, 6 insertions(+), 6 deletions(-)
| 4bbb8c79 | 2021-08-15 | test Q12->Q11                                      | 1 file changed, 6 insertions(+), 6 deletions(-)
| b155ee80 | 2021-08-15 | test Q11->Q10                                      | 1 file changed, 6 insertions(+), 6 deletions(-)
| 44c5eaea | 2021-08-15 | test Q10->Q9                                       | 1 file changed, 6 insertions(+), 6 deletions(-)
| 79512e33 | 2021-08-15 | test Q9->Q8                                        | 3 files changed, 11 insertions(+), 11 deletions(-)
| 3bea4296 | 2021-08-15 | quiz13 -> quiz12                                   | 1 file changed, 5 insertions(+), 5 deletions(-)
| e9be1961 | 2021-08-15 | quiz12 -> quiz 11                                  | 1 file changed, 8 insertions(+), 8 deletions(-)
| d4e6d988 | 2021-08-15 | quiz11 -> quiz10                                   | 1 file changed, 8 insertions(+), 8 deletions(-)
| 812eedcd | 2021-08-15 | quiz 10 -> quiz 9                                  | 1 file changed, 17 insertions(+), 17 deletions(-)
| 78ab51ba | 2021-08-15 | rename quiz 9 to quiz 8                            | 1 file changed, 0 insertions(+), 0 deletions(-)
| 7f44c8e5 | 2021-08-15 | tab and ac ids for quiz 9 to quiz 8                | 1 file changed, 12 insertions(+), 12 deletions(-)
| 8ea18529 | 2021-08-15 | Split TWP50                                        | 7 files changed, 386 insertions(+), 373 deletions(-)
| 31952339 | 2021-08-14 | Merge branch 'master' into split-TWP65             |
| 9682bdd1 | 2021-08-14 | Merge branch 'master' into Split-TWP60             |
| 617fe514 | 2021-08-04 | split TWP65                                        | 6 files changed, 228 insertions(+), 285 deletions(-)
| b8141dbb | 2021-08-04 | Split TWP60                                        | 8 files changed, 479 insertions(+), 583 deletions(-)
| f1513981 | 2021-08-04 | remove debug view                                  | 1 file changed, 2 deletions(-)
| fdf72f33 | 2021-08-04 | Split TWP45                                        | 9 files changed, 365 insertions(+), 366 deletions(-)
| 0f7f19a5 | 2021-08-03 | Merge branch 'master' into Split-TWP58             |
| 30bc23f0 | 2021-08-03 | Merge branch 'master' into split-TWP56             |
| 77ef7aa1 | 2021-08-03 | split TWP58                                        | 4 files changed, 68 insertions(+), 84 deletions(-)
| 64441eff | 2021-08-03 | split TWP56                                        | 6 files changed, 198 insertions(+), 222 deletions(-)
| 0a1ebe42 | 2021-08-02 | Split TWP54                                        | 6 files changed, 137 insertions(+), 171 deletions(-)
| 93928b27 | 2021-07-31 | add numbered                                       | 1 file changed, 1 insertion(+)
| 1f1e6dc3 | 2021-07-31 | Split TWP47                                        | 8 files changed, 369 insertions(+), 407 deletions(-)
| ebd77873 | 2021-07-30 | translating "Banco de dados"                       | 3 files changed, 4 insertions(+), 8 deletions(-)
| 375deb9e | 2021-07-30 | split TWP42                                        | 5 files changed, 135 insertions(+), 143 deletions(-)
| 4a967746 | 2021-07-28 | Merge branch 'master' into split-TWP38             |
| 046bfcb7 | 2021-07-28 | Merge branch 'master' into split-TWP37             |
| 9af44009 | 2021-07-28 | Merge branch 'master' into split-TWP35             |
| 91f3e7b7 | 2021-07-28 | Merge branch 'master' into split-TWP33             |
| 90a46b27 | 2021-07-28 | Merge branch 'master' into split-TWP30             |
| 77d7d5d3 | 2021-07-28 | Merge branch 'master' into split-TWP25             |
| 33be845f | 2021-07-26 | Merge branch 'master' into split-TWP23             |
| 4aa19863 | 2021-07-26 | Merge branch 'master' into split-TWP20             |
| 8f9fd7b5 | 2021-07-26 | Merge branch 'master' into split-TWP18             |
| 1f5b8e60 | 2021-07-26 | Merge branch 'master' into split-TWP20             |
| 90f58ffd | 2021-07-26 | Merge branch 'master' into split-TWP18             |
| 7197a6b3 | 2021-07-26 | Merge branch 'master' into split-TWP17             |
| 3950a15b | 2021-07-26 | avoid conflicts with master                        | 1 file changed, 5 insertions(+), 5 deletions(-)
| d5b4dc6d | 2021-07-26 | avoid conflicts with master                        | 1 file changed, 4 insertions(+), 4 deletions(-)
| c0e7378c | 2021-07-26 | avoid conflicts with master                        | 1 file changed, 3 insertions(+), 3 deletions(-)
| ce8e296b | 2021-07-26 | Merge branch 'master' into split-TWP15             |
| e071507d | 2021-07-26 | Merge branch 'master' into Split-TWP10             |
| c5c60566 | 2021-07-26 | delete :numbered: from TWP40                       | 1 file changed, 1 deletion(-)
| f7132785 | 2021-07-26 | delete :numbered:                                  | 1 file changed, 1 deletion(-)
| 1306c2b0 | 2021-07-26 | delete :numbered:                                  | 1 file changed, 1 deletion(-)
| 71a8b429 | 2021-07-26 | delete :numbered:                                  | 1 file changed, 1 deletion(-)
| ae6e46b8 | 2021-07-26 | delete :numbered:                                  | 1 file changed, 1 deletion(-)
| 71351137 | 2021-07-26 | delete :numbered:                                  | 1 file changed, 1 deletion(-)
| 9647ff0f | 2021-07-26 | delete :numbered:                                  | 1 file changed, 1 deletion(-)
| da7306e8 | 2021-07-26 | delete :numbered:                                  | 1 file changed, 1 deletion(-)
| 41a214fd | 2021-07-26 | delete :numbered:                                  | 1 file changed, 1 deletion(-)
| ff45aeec | 2021-07-26 | delete :numbered:                                  | 1 file changed, 1 deletion(-)
| 96fb3926 | 2021-07-26 | delete :numbered:                                  | 1 file changed, 1 deletion(-)
| 17990fff | 2021-07-26 | delete :numbered:                                  | 1 file changed, 1 deletion(-)
| 4e5bcd8d | 2021-07-26 | delete :numbered:                                  | 1 file changed, 1 deletion(-)
| 17fa6088 | 2021-07-26 | delete :numbered:                                  | 1 file changed, 1 deletion(-)
| 0b37db17 | 2021-07-24 | split TWP38                                        | 7 files changed, 215 insertions(+), 213 deletions(-)
| 304ed30f | 2021-07-24 | split TWP37                                        | 9 files changed, 418 insertions(+), 391 deletions(-)
| 4f1ab3d7 | 2021-07-24 | Split TWP35                                        | 7 files changed, 192 insertions(+), 179 deletions(-)
| 706ecf43 | 2021-07-23 | Making a subsection                                | 1 file changed, 1 insertion(+), 1 deletion(-)
| a169a17a | 2021-07-23 | split TWP33                                        | 12 files changed, 420 insertions(+), 420 deletions(-)
| c69f1f14 | 2021-07-23 | Update activecode and codelens ids                 | 4 files changed, 5 insertions(+), 5 deletions(-)
| bb171cf5 | 2021-07-23 | split lecture TWP30                                | 10 files changed, 429 insertions(+), 429 deletions(-)
| 6d32b6af | 2021-07-23 | Split TWP25                                        | 8 files changed, 351 insertions(+), 353 deletions(-)
| efbc1839 | 2021-07-23 | Update test_TWP23.py                               | 1 file changed, 10 insertions(+), 10 deletions(-)
| c0c0ae1a | 2021-07-22 | split lecture TWP23                                | 9 files changed, 417 insertions(+), 417 deletions(-)
| d08e10e1 | 2021-07-22 | split lecture TWP20                                | 8 files changed, 229 insertions(+), 225 deletions(-)
| def913cd | 2021-07-22 | Update test_TWP18.py                               | 1 file changed, 4 insertions(+), 4 deletions(-)
| 673a8aa8 | 2021-07-22 | split lecture TWP18                                | 10 files changed, 310 insertions(+), 314 deletions(-)
| adbcb559 | 2021-07-21 | split lecture TWP17                                | 8 files changed, 230 insertions(+), 222 deletions(-)
| 47550a15 | 2021-07-21 | split lecture TWP15                                | 9 files changed, 325 insertions(+), 325 deletions(-)
| 554eda53 | 2021-07-21 | split lecture TWP10                                | 10 files changed, 203 insertions(+), 201 deletions(-)
| 931ecc2a | 2021-07-21 | activecode and codelens ids                        | 9 files changed, 27 insertions(+), 26 deletions(-)
| 7df2d101 | 2021-07-20 | make subsection instead of section                 | 1 file changed, 1 insertion(+), 1 deletion(-)
| d3a87d37 | 2021-07-20 | split lecture TWP05                                | 19 files changed, 719 insertions(+), 730 deletions(-)
| dd03736e | 2021-07-19 | Review fixes                                       | 3 files changed, 12 insertions(+), 10 deletions(-)
| 0ebde9f9 | 2021-07-19 | delete whitespaces                                 | 4 files changed, 4 insertions(+), 4 deletions(-)
| 26bb3865 | 2021-07-19 | Update _sources/lectures/TWP23.rst                 | 1 file changed, 1 insertion(+), 1 deletion(-)
| 1146ed43 | 2021-07-19 | Update _sources/lectures/TWP17.rst                 | 1 file changed, 1 insertion(+), 1 deletion(-)
| 0935be4d | 2021-07-17 | Merge branch 'toctree' of https://github.com/angelasofiaremolinagutierrez/PyZombis into toctree |
| eec26d3e | 2021-07-17 | add keywords activecode                            | 10 files changed, 27 insertions(+), 17 deletions(-)
| d1eb481c | 2021-07-16 | Delete debug comments and tool                     | 1 file changed, 5 deletions(-)
| 04163ef2 | 2021-07-16 | flake 8                                            | 1 file changed, 2 insertions(+)
| fbdf4aaa | 2021-07-16 | rename test_TWP45                                  | 1 file changed, 0 insertions(+), 0 deletions(-)
| f23ec9ee | 2021-07-16 | update_playwright_test                             | 3 files changed, 18 insertions(+), 3 deletions(-)
| 1cd36dd4 | 2021-07-16 | TWP40 splitted                                     | 15 files changed, 379 insertions(+), 390 deletions(-)
| 659f19c0 | 2021-07-16 | adding suggestions                                 | 1 file changed, 11 insertions(+), 22 deletions(-)
| 27651eba | 2021-07-16 | Delete debug comments and tool                     | 1 file changed, 5 deletions(-)
| ee5f94b7 | 2021-07-16 | flake 8                                            | 1 file changed, 2 insertions(+)
| a9bca9d9 | 2021-07-16 | rename test_TWP45                                  | 1 file changed, 0 insertions(+), 0 deletions(-)
| 66fe9d9c | 2021-07-16 | update_playwright_test                             | 3 files changed, 18 insertions(+), 3 deletions(-)
| 0cbcb931 | 2021-07-16 | TWP40 splitted                                     | 15 files changed, 379 insertions(+), 390 deletions(-)
| 023e8cdd | 2021-07-15 | Styling title                                      | 1 file changed, 9 insertions(+), 5 deletions(-)
| e511b69f | 2021-07-14 | Suggestion                                         | 1 file changed, 1 insertion(+), 1 deletion(-)
| 450eecae | 2021-07-14 | center-video                                       | 1 file changed, 12 insertions(+)
| f4908b23 | 2021-07-14 | Update _sources/lectures/TWP17.rst                 | 1 file changed, 1 insertion(+), 1 deletion(-)
| eef2128b | 2021-07-13 | Add intro video                                    | 1 file changed, 7 insertions(+), 9 deletions(-)
| e0fdee79 | 2021-07-12 | Update _sources/lectures/TWP38.rst                 | 1 file changed, 1 insertion(+), 1 deletion(-)
| da85a2b7 | 2021-07-11 | Translation mistake on TWP05                       | 1 file changed, 5 insertions(+), 4 deletions(-)
| fe280f29 | 2021-07-10 | Test for TWP38 exercise                            | 1 file changed, 27 insertions(+), 44 deletions(-)
| 97383f14 | 2021-07-10 | Change screenshots on TWP33 and TWP38. Duplicated titles | 12 files changed, 93 insertions(+), 232 deletions(-)
| b73a8de0 | 2021-07-10 | Update TWP30.rst                                   | 1 file changed, 57 insertions(+), 96 deletions(-)
| 7ec494ba | 2021-07-09 | Table and repeated titles                          | 3 files changed, 39 insertions(+), 89 deletions(-)
| 85a50dba | 2021-07-08 | Scroll to top                                      | 1 file changed, 15 insertions(+), 5 deletions(-)
| 23ad232c | 2021-07-08 | Extra interpreter and redaction fix                | 1 file changed, 15 insertions(+), 4 deletions(-)
| ce64d924 | 2021-06-07 | General navigation test with playwright            | 2 files changed, 14 insertions(+)
| 0145d7f3 | 2021-05-24 | Formatting text in exercise 11 - Quiz 1            | 1 file changed, 1 insertion(+), 1 deletion(-)
| e7f8be6e | 2021-05-22 | Fixing bugs on lectures TWP05.rst and TWP25.rst    | 2 files changed, 2 insertions(+), 2 deletions(-)
| 9a179e8a | 2021-03-31 | Eliminar espacios innecesarios.                    | 1 file changed, 2 insertions(+), 6 deletions(-)
| 1e8865af | 2021-03-30 | Quiz1                                              | 1 file changed, 214 insertions(+)
| d2d9a45c | 2021-03-30 | Fixed unit test exercise 3-Quiz 1                  | 1 file changed, 2 insertions(+), 2 deletions(-)
| e9c95ee4 | 2021-03-30 | Merge branch 'master' of https://github.com/angelasofiaremolinagutierrez/PyZombis |
| 6b3dcb53 | 2021-03-30 | Quiz 1 - Excercises 1, 2 and 4                     | 3 files changed, 85 insertions(+), 3 deletions(-)
| 91a33eff | 2021-03-29 | Delete .vscode directory                           | 1 file changed, 3 deletions(-)
| c56ac680 | 2021-03-29 | Fixed identation bugs and some translations.       | 3 files changed, 22 insertions(+), 17 deletions(-)

Code to get git log:
`git log --pretty=format:"| %h | %as | %<(50)%s | " --shortstat --author=angelasofiaremolinagutierrez@gmail.com --author=angela.remolina.2019@upb.edu.co`
