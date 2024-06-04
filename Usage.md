***

# Homepage & Setup

![ppv_home](https://github.com/elecarno/ppv-course-packages/assets/54546385/f99890f6-28bc-4245-8aab-bd998abc3c05)

The PPV home screen contains three main areas of information.

## Package List & Loading Packages
Courses are loaded into the application using a package system, the Package List is where you will see a list of the courses you have loaded into the application. If there are no course packages loaded, it will be empty.

To load a course into the application, first download a course package from the official [releases page](https://github.com/elecarno/ppv-course-packages/releases). See [[Custom Packages]] for information on creating your own package or using packages from alternative sources.

Once you have downloaded a package, select the button entitled `Load Course Package`. This will open a file selection prompt where you can navigate to the location of your downloaded package and select it. The course package loader will only accept zip files. Do not change the name of the package zip file or it will not work (packages must be named according to their respective [[PPV Course ID|PPV IDs]]).

Upon selection and opening of the package using the file dialogue, the package should appear in the list as shown below. This may take a few seconds. If the package does not appear, then the application may need to be restarted. If the package still does not appear, then it may have been formatted incorrectly and will not work without corrections (to learn about how to correct or adjust packages, see [[Custom Packages]]).

![ppv_package_loaded](https://github.com/elecarno/ppv-course-packages/assets/54546385/cb6ba7c2-9747-4e7e-9955-1a42a5ee3c47)

The number below the name of the package indicates how many papers are contained within the package (a single 'paper' in this case is defined as a complete set of a question paper, marking instructions, and supplementary sheet if applicable).

On Windows, loaded course packages are stored in `%AppData%/Roaming/past_paper_viewer/LoadedPackages`

### Selecting a Paper to View
Once a course is loaded, you may view a paper by selecting the course from the Package List, whereby you will be prompted to select a level (National 5, Higher, or Advanced Higher), and from there prompted to select a year, and finally which paper you would like to view within that year.

## Custom PDF Loader
The Custom PDF Loader allows you to use any PDFs of your own within the PPV viewing environment. Use the selection buttons as indicated to open a file dialogue which will allow you to input your PDFs, then press the button entitled `View Loaded PDFs`. You do not need to load a PDF into every slot, as the viewing environment will adapt to what you have loaded.

## Footer
The footer contains extra links relating to the application, remains visible at all times.
- Pressing the copyright will take you to a page containing the licensing information for the application.
- `Feedback Form` will take you to a google forms page where you can submit direct feedback about the application (this requires an internet connection)
- `Patch Notes` will take you to the release history of the application.
- Pressing the version number in the bottom right will take you back to the Homepage from any other part of the application.

# Viewing Environment
![ppv_viewer](https://github.com/elecarno/ppv-course-packages/assets/54546385/8c23f4cc-337b-4807-946a-50df7cad9914)

The PPV Viewing Environment is where papers will be displayed. It contains tools to help you navigate and format how they are shown.

The 'Paper Loaded' display will show the full name of the paper that has been loaded into the Viewing Environment, formatted with the level, course, year, and paper name.

Each document shown will have its own Paper Navigation that can be used to scroll manually through the pages of the document.

To return to the paper selection screen, press the `Back to Papers` button in the top left.

## Paper Toggles
The Paper Toggles can be used to show/hide specific documents related to the paper. A blue icon denotes a paper set to be shown, a gray icon denotes a paper set to be hidden. The Viewing Environment will only show toggles for the documents which are available (i.e: if the paper does not contain any Supplementary Sheets, the Supplmentary Sheet toggle will not be shown).
- The 'Document' icon is used for Supplementary Sheets and will always be placed on the left.
- The 'Open Book' icon is used for Question Papers (this will be the only paper set to be shown when the Viewing Environment is initially loaded).
- The 'Pen' icon is used for Marking Instructions and will always be place on the right.

## Maximise/Minimise Button
The Maximise/Minimise Button is used to toggle the scale of the paper being shown. When set to maximised, the paper will fit the width of the screen/application window. When minimised, it will be set to 70% width. Note that the button only takes affect when only one document is being displayed, as if there is more than one being shown both documents will be set to take up the full width no matter what.

## Question Outliner
Contained within the Viewing Environment is an algorithm that will attempt to parse and outline the structure of the questions within the paper. This information is displayed within the Question Outline which can be opened by pressing the `Show Questions Outline` button in the top right corner (it will be hidden by default).

The Question Outline contains four columns:
- A question number column.
- A question article column (this will be left blank if the question is a standalone number)
- The page number of the question in the Question Paper (shown as `QP: [page number]`)
- The page number of the question in the Marking Instructions (shown as `MI: [page number]`)

In the case of the final two columns, if a question spans mulitple pages on a document this will be shown as the first page of the question and the final page of the question with a hyphen in between the two numbers.

Pressing a question in the Question Outline will move both the Question Paper and Marking Instructions documents to the relevant page for that question.

The algorithm is continually in development and may not function perfectly or with all papers.