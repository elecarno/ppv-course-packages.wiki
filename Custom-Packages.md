This page outlines the construction of PPV Course Packages, and by extension contains the necessary information needed to edit or create a course package.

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

If a paper contains more than one supplmentary sheet (such as with the Higher Geography papers), these must be collated into one `.pdf` file and named according to the system as shown above.

In the case of a subject where there are multiple papers, the same rules still apply - and the `[Document Type]` prefix system allows these papers to be differentiated and grouped through naming convenction only. For the 2022 Higher Chemistry exam this is as follows:

**For Paper 1:**
- Question Paper -> `chem_nh_2022_p1.pdf`
- Marking Instructions -> `chem_nh_2022_p1_mi.pdf`

**For Paper 2:**
- Question Paper -> `chem_nh_2022_p2.pdf`
- Marking Instructions -> `chem_nh_2022_p2_mi.pdf`

## Package Data
Also contained directly within the package (alongside the level folders) is a `.json` file called `package_data.json`. This file contains information on the structure of the package so that it can be correctly by the Past Paper Viewer.

**Underlying Structure**
```json
{
    "course": "[Course ID]",
    "data": {
        "[Level]": [
            { "[Paper 1]" }
            { "[Paper 2]" }
        ]
    }
}
```

Where:
- `[Course ID]` is the unique PPV identifier code for the course, a full list of these identifiers can be found in: [[PPV IDs]].
- `[Level]` is the level code as described in the [Structure](#Structure) section above.

The `[Level]` keys are defined as an array of objects that each contain the data for a single paper. This is structured as follows:
```json
{
    "name": "[file name without .pdf extension]"
    "path": "[full path of file relative to base directory]"
    "mi": {
        "name": "[file name without .pdf extension]"
        "path": "[full path of file relative to base directory]"
    }
    "sp": {
        "name": "[file name without .pdf extension]"
        "path": "[full path of file relative to base directory]"
    }
}
```

In this case "`file`" refers to the `.pdf` file of the question paper, marking instructions, or supplementary sheet as appropriate.
File paths are generated with the Window's style which uses `\\` to separate directories, however the package should also function using the `/` standard.

### Examples
**Example of Paper Object** - Taken from the Graphics Course Package (`grc.zip`)
```json
{
    "name": "grc_n5_2023_qp",
    "path": "n5\\2023\\grc_n5_2023_qp.PDF",
    "mi": {
        "name": "grc_n5_2023_qp_mi",
        "path": "n5\\2023\\grc_n5_2023_qp_mi.PDF"
    },
    "sp": {
        "name": "grc_n5_2023_qp_sp",
        "path": "n5\\2023\\grc_n5_2023_qp_sp.pdf"
    }
}
```

**Example of a `package-data.json` containing a full National 5 level structure** - Taken from the Graphics Course Package (`grc.zip`)
```json
{
    "course": "grc",
    "data": {
        "n5": {
            "2018": [
                {
                    "name": "grc_n5_2018_qp",
                    "path": "n5\\2018\\grc_n5_2018_qp.PDF",
                    "mi": {
                        "name": "grc_n5_2018_qp_mi",
                        "path": "n5\\2018\\grc_n5_2018_qp_mi.PDF"
                    }
                }
            ],
            "2019": [
                {
                    "name": "grc_n5_2019_qp",
                    "path": "n5\\2019\\grc_n5_2019_qp.PDF",
                    "mi": {
                        "name": "grc_n5_2019_qp_mi",
                        "path": "n5\\2019\\grc_n5_2019_qp_mi.PDF"
                    }
                }
            ],
            "2022": [
                {
                    "name": "grc_n5_2022_qp",
                    "path": "n5\\2022\\grc_n5_2022_qp.PDF",
                    "mi": {
                        "name": "grc_n5_2022_qp_mi",
                        "path": "n5\\2022\\grc_n5_2022_qp_mi.PDF"
                    }
                }
            ],
            "2023": [
                {
                    "name": "grc_n5_2023_qp",
                    "path": "n5\\2023\\grc_n5_2023_qp.PDF",
                    "mi": {
                        "name": "grc_n5_2023_qp_mi",
                        "path": "n5\\2023\\grc_n5_2023_qp_mi.PDF"
                    },
                    "sp": {
                        "name": "grc_n5_2023_qp_sp",
                        "path": "n5\\2023\\grc_n5_2023_qp_sp.pdf"
                    }
                }
            ]
        }
    }
}
```

# Assisted Package Generation
Contained within the PPV Course Packages repository source code (`github.com/elecarno/ppv-course-packages`) are two Python scripts that can be used to quickly generate a course package.

## Sorting the PDFs
In a folder with the `pdf_softer.py` script, create a new folder named with the Course ID ([[PPV IDs]]) of the course you intend of package. Next, within the script edit the `directory` variable at the top (line 3) so that it is assigned the same Course ID, e.g: `directory = "grc"` (Graphic Communication).

Within the Course ID named folder, place all of the original `.pdf` files of the papers that you will be packaging. It is advisable that you keep the original filenames as the script is designed to detect SQA naming conventions and convert the filenames to the PPV system. Once the folder contains all the files you wish to package, the script can be run. If any files are leftover (i.e: not sorted into the file structure) then they likely were not detected correctly and must be sorted manually. It is also advisable that you check through the package to ensure all files are named correctly.

## Generating the Package Data
After sorting the package file structure, the `package_json_parser.py` script can be used to generate the `package_data.json` file for the package. Similarly to the `pdf_sorter.py` script, look for the `root_dir` variable (line 28) and set it to the Course ID of your package, e.g: `root_dir = "./grc". The script can then be run and the resulting file checked for any errors that may need to be manually corrected.

Once you have verified the validity of the file structure, file names, and the contents of the `package_data.json` file, the package folder can be compressed into `.zip` format and loaded into the Past Paper Viewer. 