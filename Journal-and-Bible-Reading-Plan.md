# Journal and Bible Reading Plan

"Journal and Bible Reading Plan" is a UBA menu plugin, installed by default, available from version 31.02.

<img width="960" alt="Journal_and_Bible Reading_Plan" src="https://user-images.githubusercontent.com/25262722/177005980-5d6d337a-dd9d-455a-a70c-f64c013b9069.png">

# When it is first launched

On the left side,

* A calendar is displayed on the left, with today selected by default.
* Jewish day, month and festival of the selected day is displayed under the calendar.  Festival information is only available if the selected day falls within a Jewish festival.
* Buttons at the left column bottom open, edit or search journal.
* Users can manually select a day different from today.  With day selection changed, users can open or edit journal written for different days.

In the middle,

* A list is of saved journals is displayed in the middle.  Only entries within the month being shown on the calendar is displayed.  Therefore, the list changes when users change the month of the calendar.
* The list also changes when users preform a search for journals.
* Clicking a journal title on the list quickly select the corresponding date on the calendar.  With the date selected, users can read or edit the journal for the date.
* The refresh button at the bottom helps users quickly display available journals within a month after doing a search.

On the Right,

* A 365-Day Bible Reading Plan is displayed.  Read more about it in the rest of this wiki page.
* Clicking the today information text quickly select today on the calendar.  This is useful when users manually select a day different from today and want to select today again.

# 365-Day Bible Reading Plan

The reading plan is provided by https://www.biblica.com/resources/reading-plans/ online.

It is designed for a whole year reading with each portion is read each day.

However, user can read at their own pace, as user can have scroll through the whole list and use the "Save Reading Progress" to help tracking their pace.

Each portion is "checkable" to work with "Save Reading Progress" feature described below.

# 4 Buttons

There are 4 action buttons on this window:

- <b>"Open in Tabs"</b> - This opens the selected passages with UBA Bible Window tabs.  Each passage is opened in a single tab.  Therefore, for example, if there are four passages in the selected collection, they are separately opened into four tabs.

- <b>"Hide Checked Items"</b> - Both checked and unchecked items are displayed by default.  The "Hide Checked Items" offers an options to hide those are checked, i.e. those portions being read.

- <b>"Reset All Items"</b> - This simply uncheck all available checkboxes.  It is designed to reset all items so users can begin another cycle of reading.

- <b>"Save Reading Progress"</b> - This is designed to help users to track their progress.  After reading each portion, user click its corresponding checkbox to have it checked.  The "Save Reading Progress" keeps a copy of checked items so they are displayed next time when the window is opened again.  Records are saved locally in "plugins/menu/Bible Reading Plan.txt" inside UBA home directory.  [Remarks: Checking the items and closing the window without saving doesn't keep any new changes.]

