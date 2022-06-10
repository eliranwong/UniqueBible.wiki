# Charts and Table

With context plugin "Charts and Table", you can generate:

* a bar chart
* a pie chart
* a table

based on bible references found in the text selection.

The generated charts and table show bible reference distribution by books.

This feature work on any text content displayed on Bible / Study Window.

# With text selection

With text selection, charts generated are based on bible verse reference(s) in the selected text, if any.

1) Select text from Bible / Study Window

2) Right-click

3) Select "plugins > Charts and Table"

<img width="1440" alt="table_charts1" src="https://user-images.githubusercontent.com/25262722/173030797-8d45b7bd-ac26-46b2-8d8d-757c968708fe.png">

# Without text selection

Without text selection, charts generated are based on bible verse reference(s) in the whole text displayed on a Bible / Study Window tab.

1) Right-click on a Bible / Study Window tab

2) Select "plugins > Charts and Table"

# Screenshot

For example, a table, a pie chart and a bar chart are generated from cross-references result of Psalm 72:2.

When PySide6 is used, UBA uses QChart to display pie chart and bar chart.

<img width="1437" alt="table_charts2" src="https://user-images.githubusercontent.com/25262722/173030781-5a84638c-2fc1-4bb1-8e3c-67bff259ff4f.png">

When PySide2 or PyQt5 is used, UBA uses HTML to display pie chart and bar chart.

<img width="1440" alt="table_charts3" src="https://user-images.githubusercontent.com/25262722/173044927-30462f65-90f1-4006-98e4-1ee47e93cb30.png">

