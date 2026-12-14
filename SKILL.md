---
name: diplomabyte-study-generator
description: Turns an uploaded chapter-notes PDF from a Bangladeshi polytechnic CST subject (BTEB 2022 curriculum) into a self-contained interactive HTML study page with a chapter summary, practice questions with answers, a timed model test, and flashcards. Use this whenever the user uploads a study PDF, mentions DiplomaByte, BTEB, polytechnic CST subjects, model tests, practice questions, flashcards, or wants study material for an exam, even if they only say "make me a test from this chapter" or "help me revise this".
---

# DiplomaByte Study-Material Generator

This skill turns one chapter of notes into a study page a diploma student can open in any browser, study offline, and use before an exam. The user is a 7th-semester Computer Science & Technology student who uploads subject PDFs (subject name, chapter number, notes) and wants practice before the exam.

## What the user gets

One HTML file per chapter with four sections, all in one page:

1. **Summary**: the chapter's key points, short and organised under the chapter's own headings.
2. **Practice**: questions with answers hidden until the student reveals them. Mix short, MCQ, and long questions in the style of BTEB exams.
3. **Model test**: a timed set of questions with an answer key and a score at the end.
4. **Flashcards**: term and definition pairs, flipped on click.

## Step 1: Read the PDF

Uploaded files are at `/mnt/user-data/uploads/`. Read the whole chapter before writing anything. If the PDF is scanned (no selectable text), run OCR first using the pdf skill. Extract text with `pdfplumber` for normal PDFs:

```python
import pdfplumber  # open the PDF so its text can be read

with pdfplumber.open("/mnt/user-data/uploads/chapter.pdf") as pdf:  # open the uploaded chapter
    pages = [page.extract_text() or "" for page in pdf.pages]  # text per page, empty string if none
chapter_text = "\n".join(pages)  # join pages into one string for generation
```

Record three things from the PDF: the subject name, the chapter number, and the chapter title. If any of them is missing, ask the user one short question before continuing.

## Step 2: Choose the language

Check the language of the notes:

- If the notes are in English, write everything in English.
- If the notes are in Bangla, write everything in Bangla, keeping standard technical terms in English in brackets the first time (for example, "ডেটাবেস (Database)").
- If the notes mix both, match the notes' mix.

The user has said that the language depends on the subject. If it is unclear, ask.

## Step 3: Stay grounded in the notes

This is the most important rule. Every question, answer, summary point, and flashcard must come from the uploaded notes.

- Do not add facts from outside the PDF. If a concept seems missing, leave it out or flag it in the reply, for example "The notes do not cover X, so I did not add it."
- Answers must be checkable against the notes. Where useful, add a short "From notes: section 2.3" reference after an answer.
- Use exam-style wording. Long questions use "Explain", "Describe", "Differentiate between", or "Write short notes on". MCQs have four options with one correct answer.

## Step 4: Generate the content

Aim for the following amounts unless the user asks for more or less. Scale them down for short chapters.

| Section | Amount |
|---|---|
| Summary | 6 to 10 key points, grouped under the chapter's own headings |
| Practice | 10 short, 5 MCQ, 3 long, each with an answer |
| Model test | 20 marks total: 5 MCQ (1 mark each), 5 short (2 marks each), 2 long (5 marks each) |
| Flashcards | 12 to 20 cards, each one term and one short definition |

Keep answers brief but complete. A long answer should be a clean model answer a student could write in an exam, not a paragraph of notes.

## Step 5: Build the HTML page

Write one self-contained HTML file. Put all CSS and JavaScript inline. Do not load external fonts, scripts, or images. Do not use `localStorage`.

Structure:

- A header with the subject name, chapter number, and chapter title.
- Four tabs: Summary, Practice, Model Test, Flashcards. Only one tab shows at a time.
- Practice answers are hidden behind a "Show answer" button for each question.
- The model test has radio buttons for MCQs and text areas for written answers. When the student clicks "Submit", the page shows the answer key and the MCQ score. Written answers are compared against the model answer by the student, so the page shows the model answer next to each one.
- Flashcards flip on click, and a "Shuffle" button reorders them.

Design guidance, so the page does not look like a generic template:

- Use one typeface family for body text and a second only for headings, and make the two clearly different. A serif body face suits long notes; a sans-serif works for the controls.
- Set body line length under 80 characters.
- Use a calm palette of paper and ink tones with one accent colour. Avoid gradient washes, rounded cards with identical shadows, and all-caps eyebrow labels.
- Support Bangla with a font stack that includes `"Noto Sans Bengali"`, and set `lang="bn"` on Bangla text blocks.
- Make the page work on a phone. Tabs wrap, and buttons are at least 44px tall.
- Respect `prefers-reduced-motion`. Keep motion to the flashcard flip only.

Save the file as `/mnt/user-data/outputs/<subject-slug>-ch<NN>.html`, for example `/mnt/user-data/outputs/data-structures-ch03.html`, then present it with `present_files`.

## Step 6: Check before presenting

Before presenting the file, check:

- Every question has an answer, and every answer is in the notes.
- The MCQ answer key matches the options.
- The total marks in the model test add up to 20.
- The page opens with no console errors.
- The file has no external links.

Then reply in one or two sentences: the file name, the number of questions and flashcards, and any part of the chapter you could not cover.

## Edge cases

- **Multiple chapters in one PDF**: produce one HTML file per chapter, and ask before splitting if the chapter boundaries are unclear.
- **Very long chapters (over about 15 pages)**: work through the chapter in sections, then combine the results into one file. Do not drop topics silently.
- **Scanned pages with poor OCR**: show the user the OCR text for the unclear parts and ask them to correct it before generating the content.
- **Diagrams and tables**: describe them in words in the summary, and do not invent details the diagram does not show.
- **The user asks for a different format**: a Word or PDF version is possible with the docx or pdf skills, but the default and preferred output is the HTML page.
