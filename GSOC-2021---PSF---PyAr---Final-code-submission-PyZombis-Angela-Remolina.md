# Final Code Submission
Hello to all readers! My name is Angela Remolina, I took part of GSOC 2021 with the organization: **Python software foundation** and the suborganization **Python Argentina**. This document has the records of everything that was accomplished by me during Google Summer of Code 2021 for the PyZombis project.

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

## General summary

* Contrubution directly to PyZombis: [commit history](https://github.com/PyAr/PyZombis/commits?author=angelasofiaremolinagutierrez).
* Contribution from Runestone to PyZombis: [commit history](https://github.com/angelasofiaremolinagutierrez/RunestoneComponents/commits?author=angelasofiaremolinagutierrez&before=3f27c9735e30506c6301742e51ca3d24dc5c516b+35).