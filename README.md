# GPACALC

GPACALC is an iOS app for tracking semester GPA and cumulative CGPA. Students can enter subjects and credits, define the grade points used in each semester, and view their results on the home screen.

## Features

- Calculate credit-weighted GPA for each semester and CGPA across semesters.
- Maintain a separate grading scale for each semester.
- Add, edit, and delete subjects and grade entries.
- See total credits alongside credits with recognized grades.
- Choose light, dark, or system appearance.
- Keep records locally with SwiftData and access the in-app help guide.

## Getting started

### Requirements

- A Mac with macOS and Xcode installed.
- Xcode 15 or later and an iOS 17 or later simulator or device.

### Open and run

1. Clone the repository and enter the project directory.

   ```bash
   git clone https://github.com/nitish1705/GPACALC.git
   cd GPACALC
   ```

2. Open the Xcode project.

   ```bash
   open GPACALC.xcodeproj
   ```

3. Select the GPACALC scheme and an iOS simulator in Xcode. Press `Cmd + R` to build and launch the app.
4. To run on a physical device, select your device and configure signing with your Apple development team in the target settings if Xcode requests it.

## Using the app

### Create a semester and grading scale

1. On the home screen, tap **Add Semester** and open the new semester card.
2. Tap the sliders icon in the semester toolbar to open **Grade Settings**.
3. Tap **Add New Grade**, enter a grade name and its point value, then tap **Done**. Repeat for each grade in your institution's scale.
4. Swipe left on a grade to edit or delete it. Return to the semester screen when finished.

### Enter subjects and review results

1. Tap **Add Subject** in the semester screen.
2. Enter the subject name and credit value, then select a grade from that semester's scale. Tap the plus button to save.
3. Swipe left on a subject to edit or delete it. Use the home icon to return to the semester list.
4. Read the semester GPA in the detail screen and the cumulative CGPA on the home screen. Swipe left on a semester card to delete it.

Use the gear on the home screen to change appearance or open **Help & Tutorial**. The app stores its appearance preference under `appTheme` using `light`, `dark`, or `system`.

## How calculations work

For each subject with a grade found in its semester's scale, the app multiplies the grade points by the subject's credits.

```text
GPA = sum(grade points × subject credits) / sum(scored credits)
```

For example, with A = 4.0 and B = 3.0:

| Subject | Credits | Grade | Weighted points |
| --- | ---: | --- | ---: |
| Mathematics | 3 | A | 12.0 |
| Physics | 2 | B | 6.0 |
| Seminar | 1 | Unassigned | — |

The semester has 6 total credits and 5 scored credits. Its GPA is `(12 + 6) / 5 = 3.60`.

CGPA uses the same weighted calculation across all semesters, matching each subject against its own semester's scale. It does not average the displayed semester GPAs. Subjects with an unrecognized grade are excluded from scored credits and GPA/CGPA calculations. If scored credits are zero or less, the calculation returns `0.0`. The interface displays GPA and CGPA to two decimal places.

## Project layout

```text
GPACALC.xcodeproj/             Xcode project
GPACALC/
  GPACALCApp.swift             App entry point and SwiftData container
  ContentView.swift            Home screen and semester cards
  semesterView.swift           Subject list and editing screens
  semesterDetails.swift        Semester model and relationships
  Subject.swift                Subject model
  gradeSettings.swift          Grade scale editor
  gradeSettingsModel.swift     Grade name and point model
  calculations.swift           GPA, CGPA and credit calculations
  Settings.swift               Appearance and help settings
  HelpGuideView.swift          Illustrated help pages
  Assets.xcassets/             App assets
GPACALCUITests/
  GPACALCUITests.swift         UI navigation test
```

The app uses SwiftUI for its interface and SwiftData for local persistence. `semesterDetails` owns its subjects and grade settings through cascade-delete relationships. `Subject` stores a name, credit value and grade string, while `gradeSettingsModel` maps a grade string to a point value.

## Testing

In Xcode, select an iOS simulator and press `Cmd + U` to run the test suite. The existing UI test opens Settings, checks its title, returns home and checks the home title. View results in Xcode's Test navigator.

## License

GPACALC is available under the [MIT License](LICENSE).
