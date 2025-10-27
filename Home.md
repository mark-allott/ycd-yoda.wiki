This repo is a clone of the original hosted on the [YorkCodeDojo](https://github.com/YorkCodeDojo/yoda) GitHub page.

The premise of the various exercises are to create "boot files" for a fictitious computer / processor that the "City of York" have created for their space-race endeavours. Details of the computer / processor are detailed within the supplied [manual](https://github.com/YorkCodeDojo/yoda/blob/main/manual.md) and we, as the outsourced programming supplier, are meant to supply the required boot files for the exercises.

The basic layout for the various branches I created to perform the tasks are as follows:

<img width="863" height="375" alt="yoda-branches" src="https://github.com/user-attachments/assets/72050ec3-eaf4-45b5-b660-3b3788c401c7" />

On the evening itself, the team I was in took the approach that as it were based in 1951, then the various nice programming languages we have today are "out of bounds". Therefore, the best approach would be to use the old "pencil and paper" approach, coupled with the use of various *nix command-line utilities (I know, Unix wasn't around back then either, but we were only willing to stretch the point _so far_!). The branch `mark-henry` details the steps taken and the [solution.md](https://github.com/mark-allott/ycd-yoda/blob/mark-henry/Mark-Henry-Manual-Method/Solution.md) file in that branch shows what took place on the night of 10-Sep-2025.

The next branch created was the `mark-csharp` branch and this details the same set of exercises (1 through 8), but using the C# language and framework net9.0. Work for this was performed after the evening and details pushed up to my personal repo, followed by a [PR into the YorkCodeDojo repo](https://github.com/YorkCodeDojo/yoda/pull/4)

The final task (exercise 9) and obviously one to "take home" after the meeting, was to design an "assembly language format" to make the programming of the system much, much easier. The basis of this would be to utilise the details in the supplied [manual](https://github.com/YorkCodeDojo/yoda/blob/main/manual.md), then create a program that could take the text file containing the source code and render the appropriate boot file. Details of my approach can be found on the dedicated page to those efforts. The branch `mark-asm` was used to add details for that work.