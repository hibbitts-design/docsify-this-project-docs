# Usage

## Commands

| Command | What it does |
| --- | --- |
| `syllabus new <folder>` | Makes a folder with a sample `syllabus.md` |
| `syllabus build <folder>` | Makes the web page and the PDF |
| `syllabus watch <folder>` | Builds again each time you save |
| `syllabus check <folder>` | Finds missing sections and broken links |

## Writing the syllabus

Each `##` heading starts a section, and the schedule is a table:

```markdown
## Schedule

| Week | Topic | Due |
| --- | --- | --- |
| 1 | Introduction | – |
| 2 | Open licences | Reading response |
```

> [!TIP]
> Run `syllabus watch` while you write – the page updates each time you save.
