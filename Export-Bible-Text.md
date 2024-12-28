Export Bible Text

# Example

To export the text of NET

> python3

> from uniquebible import config

> config.noQt = True

> config.runMode = "stream"

> from uniquebible.db.BiblesSqlite import Bible

> Bible("NET").exportToMarkdown()

## Additional Options

> Bible("NET").exportToMarkdown(agbParagraphs=True, agbSubheadings=True, standardReference=True)

# Exported Files

Find exported files at ~/UniqueBible/temp/
