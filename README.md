# English Learning Studio
A free static web app for English practice, designed for beginner learners. No API key or server is required.

## Run and publish
1. Extract the ZIP. Upload the files from this folder (including the complete `vendor` folder) into the root of a new GitHub repository. Do not upload ZIP files or private student data.
2. In GitHub repository Settings → Pages, choose Deploy from a branch, main, /(root), Save. Open the Pages site once deployment completes.
3. Open the root website as teacher. Open the same address with `?student=1` for students; it loads the public lesson.json in the repository.
4. In Safari on iPhone, use Share → Add to Home Screen. On supported browsers, the app shell can work offline after an initial online visit; the hosted lesson file is intentionally fetched fresh and requires internet. A student link containing a lesson works from a cached app shell when offline.
5. To develop/test on a computer, run `python -m http.server 8000` in the folder, then open http://localhost:8000.

## Create a lesson
- Upload selectable-text PDF (first 80 pages), DOCX, PPTX, XLSX (first sheet), CSV/TSV, plain text or exported lesson JSON. Import extracts text, not pictures, layouts or OCR. For Office files a current browser with raw deflate support is needed. PDF extraction uses bundled PDF.js; unusual encodings may require copying text manually.
- For best results paste a vocabulary list, one line per entry:
  passport | جواز سفر | Here is my passport.
  ticket | تذكرة | I have a ticket.
  For Excel, use headers Word, Meaning, Example in the first sheet; for CSV use the same three columns. Put the vocabulary items in separate rows.
- Press Generate activities. Unstructured passages yield candidate vocabulary and context-based questions, not AI translations or paraphrases.
- Review/edit vocabulary meanings, example sentences, reading passage, and the scripted speaking form. Select activities and Save lesson. The app derives questions from these fields, and skips activities lacking inputs.
- Export lesson JSON. Upload the resulting lesson.json to the root of your GitHub repository (overwrite the sample), then give learners the site URL with ?student=1. For small lessons you can instead Copy student link; it embeds the lesson in the URL.
- Publish practice content only: answers and any published file can be viewed/downloaded by anyone who has access to the site.

## Learners and reports
- Enter a student name or ID before answering, then use the activities.
- Flashcard familiarity is self-rated separately from scored answers. Other questions are automatically marked; the speaking form checks expected information and common variants, not general English quality. Speech recognition and speech playback depend on browser/system support and may use an online speech service; typing is supported.
- Click Export my progress to download a JSON report. Send the report privately to the teacher.
- Teacher uses Progress reports → Import reports and selects all received JSON files, then Export CSV for Excel. Duplicate event IDs are ignored. Reports aggregate every recorded response, including retries. There is no shared database, attendance roster, secure authentication or automatic cross-device reporting; a student can modify their local report. Use practice feedback, not formal high-stakes grades.
- The app keeps a local lesson draft and local progress in browser storage, which may get cleared. Export to back up. Never commit student reports or private datasets to GitHub.
- To remove local progress, use Clear local reports in the teacher dashboard.

## Included
- At the Airport sample lesson
- Flashcards, meaning matching, spelling, listening/dictation, sentence ordering, reading cloze, scripted speaking form, quiz, targeted retry and printable worksheet.
- Local progress summaries, difficult items and report import/CSV export.
- Mobile responsive design and installable PWA shell.
- PDF.js distributed under its accompanying Apache 2.0 license.

## Limitations
This is a rule-based static learning app. It does not generate translations, simplify reading passages by CEFR level, generate pictures, provide a conversational AI, evaluate pronunciation, or collect live class results online. Those require additional services or teacher-provided content. The lesson's level is a teacher-selected label. Automatic text extraction can be imperfect; always review lessons before sharing.
