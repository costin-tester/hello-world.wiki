 formatting
Organizing information with tables
Creating and highlighting code blocks
Autolinked references and URLs
Working with saved replies
Editing and sharing content with gists
CREATING, CLONING, AND ARCHIVING REPOSITORIES
USING GIT
COMMITTING CHANGES TO YOUR PROJECT
COLLABORATING WITH ISSUES AND PULL REQUESTS
MANAGING YOUR WORK ON GITHUB
CODESPACES
BUILDING A STRONG COMMUNITY
SEARCHING FOR INFORMATION ON GITHUB
IMPORTING YOUR PROJECTS
ADMINISTERING A REPOSITORY
VISUALIZING REPOSITORY DATA WITH GRAPHS
MANAGING SECURITY VULNERABILITIES
FINDING VULNERABILITIES AND CODING ERRORS
MANAGING FILES IN A REPOSITORY
MANAGING LARGE FILES
CUSTOMIZING YOUR GITHUB WORKFLOW
EXTENDING GITHUB
GITHUB PAGES
GITHUB SPONSORS
FINDING TALENT WITH GITHUB JOBS
WORKING WITH GITHUB SUPPORT
UNDERSTANDING HOW GITHUB USES AND PROTECTS YOUR DATA
SITE POLICY
English 
Search topics, products...
GitHub.com Writing on GitHub Working with advanced formatting Organizing information with tables
Organizing information with tables
You can build tables to organize information in comments, issues, pull requests, and wikis.

In this article
Creating a table
Formatting content within your table
Further reading
Creating a table
You can create tables with pipes | and hyphens -. Hyphens are used to create each column's header, while pipes separate each column. You must include a blank line before your table in order for it to correctly render.


| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |
Rendered table

The pipes on either end of the table are optional.

Cells can vary in width and do not need to be perfectly aligned within columns. There must be at least three hyphens in each column of the header row.

| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |
Rendered table with varied cell width

Formatting content within your table
You can use formatting such as links, inline code blocks, and text styling within your table:

| Command | Description |
| --- | --- |
| `git status` | List all *new or modified* files |
| `git diff` | Show file differences that **haven't been** staged |
Rendered table with formatted text

You can align text to the left, right, or center of a column by including colons : to the left, right, or on both sides of the hyphens within the header row.

| Left-aligned | Center-aligned | Right-aligned |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |
