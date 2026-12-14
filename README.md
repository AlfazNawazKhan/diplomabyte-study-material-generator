# DiplomaByte Study-Material Generator

A Claude skill that turns one chapter of a polytechnic CST subject PDF into an interactive study page. The page has a chapter summary, practice questions with answers, a timed model test, and flashcards, all in one HTML file that works offline.

It is built for the BTEB 2022 curriculum used by Bangladeshi polytechnic Computer Science & Technology students, and for the DiplomaByte study workflow.

## What it produces

For each uploaded chapter, the skill creates one file, for example `data-structures-ch03.html`:

- **Summary**: the chapter's key points, grouped under its own headings.
- **Practice**: short, MCQ, and long questions. Answers are hidden until the student reveals them.
- **Model test**: 20 marks in MCQ, short, and long questions, with an answer key and a score.
- **Flashcards**: term and definition pairs with flip and shuffle.

Content is written in English, Bangla, or both, depending on the subject's notes. Every question and answer comes from the uploaded PDF.

## Requirements

- Claude with skills enabled.
- A chapter PDF with selectable text. Scanned PDFs work too, but they need OCR first, and the skill will ask you to check the OCR output for unclear parts.
- A web browser to open the finished HTML file.

## Installing the skill

1. Download `SKILL.md` and keep it in a folder named `diplomabyte-study-generator`.
2. Add the folder as a skill in your Claude settings, or upload it where your team manages skills.
3. Start a new chat, so the skill is loaded.

## Using the skill

1. Upload one chapter PDF to the chat.
2. Say what you want, for example: "Make study material from this chapter" or "Create a model test for this."
3. If the skill asks for the subject name, chapter number, or language, answer in one line.
4. Open the HTML file from the download link and study in your browser.

Tip: upload one chapter at a time. Each chapter gets its own page, which keeps the questions focused.

## Example

> **You:** [uploads `DBMS_chapter3.pdf`] Make study material for this chapter. Notes are in English.
>
> **Claude:** Created `dbms-ch03.html` with 10 summary points, 17 practice questions with answers, a 20-mark model test, and 15 flashcards. The notes do not cover the chapter's final example on normalization, so I left it out.

## Limits

- The skill works from the notes you upload. It does not add outside facts, so the quality of the output depends on the quality of the notes.
- Very long chapters are split into sections, and the result is combined into one file.
- Model answers are a study aid. Check them against your teacher's notes and past papers before the exam.
- Diagrams are described in words, not redrawn.

## Customising

To change the question mix, the number of flashcards, or the mark distribution, edit the table in the "Generate the content" section of `SKILL.md`. To change the page design, edit the "Design guidance" section.

## Feedback

If a question is wrong or an answer is not in the notes, say so in the chat and ask for a corrected version of that file.
