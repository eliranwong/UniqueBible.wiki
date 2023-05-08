# Search Bible with Natural Language via ChatGPT

Two command keywords in Unique Bible App are created for users to search bible modules with natural language.

They are:

1. GPTSEARCH::: - generate a standard sql query, upon user input, and proceed a search

2. SEMANTIC::: - semantic search of bible texts

This wiki page describes the first case.

Searching with GPTSEARCH::: is faster but searching with SEMANTIC::: is more flexible.

For semantic search, read https://github.com/eliranwong/UniqueBible/wiki/Semantic-Search

# Setup

Users need to register an OpenAI account and generate a API key first at: https://platform.openai.com/account/api-keys

Read pricing at: https://openai.com/pricing

Enter your OpenAI API key in UBA:

In desktop version, launch "OpenAI API Key" dialog from menu "UniqueBible > Other Preferences".

<img width="201" alt="openai_api_key" src="https://user-images.githubusercontent.com/25262722/236951450-11aeeee8-c2a0-49fb-bbcc-9a299be3dfb2.png">

Alternately, you can set it up via "Bible Chat" plugin in desktop version:

https://github.com/eliranwong/UniqueBible/wiki/Bible-Chat-with-ChatGPT-API#quickstart

For terminal mode users, run:

> .chat

In running modes other than desktop or terminal mode, configure "openaiApiKey" entry in file "config.py"

# Usage

Enter command that starts with the keyword "GPTSEARCH" in command entry:

GPTSEARCH:::[BIBLE_VERSION(S)]:::[QUERY]

# Examples:

> GPTSEARCH:::NET:::slow to speak

> GPTSEARCH:::NET:::verses contain both Jesus and love

> GPTSEARCH:::NET:::verses contain spirit but not holy

> GPTSEARCH:::NET:::verses contain faith in chapter 3

## Remarks

Use a book number to specify a book in a GPTSEARCH::: query, for examples:

> GPTSEARCH:::NET:::verses contain faith in book 58 chapter 3

> GPTSEARCH:::NET:::verses contain faith in chapter 3 of book 58 or chapter 4 of book 45

You can verify a book numbers from UBA book menu as illustrated below:

<img width="490" alt="book_menu" src="https://user-images.githubusercontent.com/25262722/236950457-1a40d195-2e2a-4659-bbb4-d600d43b3c43.png">

# Graphical User Interface

With Master Control Search tab, enter your query directly without entry of command keyword.

<img width="1285" alt="master_search" src="https://user-images.githubusercontent.com/25262722/236953906-e402106f-df5a-4393-bce4-88de56e70287.png">

# Semantic Search

https://github.com/eliranwong/UniqueBible/wiki/Semantic-Search

# More about Using ChatGPT in UBA

https://github.com/eliranwong/UniqueBible/wiki/Bible-Chat-with-ChatGPT-API