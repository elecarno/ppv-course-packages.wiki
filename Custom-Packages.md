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
- `[Level]` is the level code as described in the [Structure](#Structure) section above.
- `[Year]` is the year of the paper. This should correspond to the year folder it is placed within.
- `[Paper Type]` is a PPV paper type code that identifies the proper name of the exam paper (i.e: "Question Paper", "Listening"). The list of valid codes can be found in [[PPV IDs]].
- `[Document Type]` is an optional prefix that is used to denote the Marking Instructions (in which case it would be `mi`) or Supplementary Sheet for a paper (in which case it would be `sp`).

### Examples
The files for the papers of the 2022 Higher Graphic Communication exam are named as follows:

- Question Paper -> `grc_nh_2022_qp.pdf`
- Marking Instructions -> `grc_nh_2022_qp_mi.pdf`
- Supplementary Sheet -> `grc_nh_2022_qp_sp.pdf`

If a paper contains more than one supplmentary sheet, these must be collated into one `.pdf` file and named according to the system as shown above. One example of this may be the Higher Geography papers.

In the case of a subject where there are multiple papers, the same rules still apply - and the prefix `[Document Type]` system allows these papers to be differentiated and grouped through naming convenction only. For the 2022 Higher Chemistry exam this is as follows:

**For Paper 1:**
- Question Paper -> `chem_nh_2022_p1.pdf`
- Marking Instructions -> `chem_nh_2022_p1_mi.pdf`

**For Paper 2:**
- Question Paper -> `chem_nh_2022_p2.pdf`
- Marking Instructions -> `chem_nh_2022_p2_mi.pdf`

