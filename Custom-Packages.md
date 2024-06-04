This page outlined the construction of PPV Course Packages, and by extension contains the necessary information needed to edit or create a course package.

# Package Definition & Editing
## Structure
PPV Course Packages rely on a specific file structure to function. The first set of folders outlines the levels available for the course. The folders `ah`, `nh`, and `n5` correspond to the levels of Advanced Higher, Higher, and National 5 respectively. Packages do not require all three to function (and in fact it is preferred that they do not contain unnessecary level folders as this will cause empty selections to appear in the viewer homepage). No other folders should be included directly within the package.

Each level folder contains a series of folders that each correspond to a particular year of examination for that course. These year folders can range from between `1970` and `2050`. If non-official past papers are being included in a package, they can be placed in an abitrary 'dead' year such at `1970`.
```
├───ah
│   ├───2018
│   ├───2019
│   ├───2022
│   └───2023
├───n5
│   ├───2018
│   ├───2019
│   ├───2022
│   └───2023
└───nh
    ├───2018
    ├───2019
    ├───2022
    └───2023
```

## Paper Naming
Each year folder then contains the papers for their respective exam diet. These papers are stored as `.pdf` files and are named systematically using keywords that are seperated by underscores. This system is as follows:

`[Course ID]_[Level]_[Year]_[Paper Type]_[Document Type (Optional)]`

Where:
- `[Course ID]` is the unique PPV identifier code for the course, a full list of these identifiers can be found in: [[PPV IDs]].
- `[Level]` is the level code as described in the [Structure](##Structure) section above. 