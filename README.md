# cst438

Student coursework for **CST 438, Software Engineering** (mostly Java and JavaScript, per the original README), CSUMB, **Fall 2020**. This repo holds the Android Studio projects and course papers from the first weeks of the term.

**Status: frozen, not maintained.** Commits run from 2020-08-24 to 2020-09-04. The Android projects target 2020-era tooling (Android Gradle plugin 3.6.2, Gradle 5.6.4, compile/target SDK 29, min SDK 26) and were not upgraded; expect to need an old Android Studio, or to upgrade the build yourself, to open and build them.

## Contents

| Path | What it is |
| --- | --- |
| `Android/` | Android Studio project `p1` (`com.kxdilbeck.p1`): a `MainActivity` with a tabbed pager (`SectionsPagerAdapter`, `PlaceholderFragment`, `PageViewModel`). |
| `Login/` | Android Studio project `Login` (`com.kxdilbeck.login`): a login screen (`LoginActivity`, `LoginViewModel`, `LoginRepository`, `LoginDataSource`) plus a second activity with fragments (`Main2Activity`, `FirstFragment`, `SecondFragment`). A screen recording of it is in [`loginVid.webm`](loginVid.webm) (about 16 MB). |
| `AndroidRepos/WK2HW01/` | Android Studio project for the week 2 homework: a login screen with the same login classes as `Login/`. |
| `AndroidRepos/inClass/` | Android Studio project from an in-class session: an empty `MainActivity`. |
| `AndroidRepos/project1_438group/` | Android Studio project for the group project 1: an empty `MainActivity` shell. |
| `in-classReview/` | Contains only IDE metadata (`.idea` files and an `app.iml`) for `project1_438group`; there is no source code in it. |
| `groupintro.pdf` | A group introduction document (probably for homework 1, going by the file names). |
| `hw01_groupIntro.PNG`, `hw01_intro.PNG` | Screenshots for homework 1 (group introduction and personal introduction, going by the file names). |
| `loginVid.webm` | Demo recording of the `Login` app. |

## Running

Open one of the project folders (`Android/`, `Login/` or a folder under `AndroidRepos/`) in Android Studio as an existing project and run it on an emulator. I have not built any of them recently, and the Android Gradle plugin and Gradle versions above are old enough that a current Android Studio will likely ask to upgrade or fail to sync.

Group work was done with classmates; they are not named here.
