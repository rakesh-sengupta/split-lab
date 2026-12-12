# Split Lab

The browser lab for the final paper of *Introduction to Neuroscience* (Krea University).
Students read Gazzaniga, Bogen & Sperry (1962), *PNAS* 48, 1765–1769, and then do three parts
(Section A of the paper: 40 of its 50 marks). Built with jsPsych 7.3.4; nothing to install.

1. **Reading check** (8 marks, 1 each). Eight multiple-choice questions on the paper.
2. **Your two half-fields** (16 marks). Screen sizing with a bank card (8.56 cm) and a viewing
   distance, then a divided-visual-field lexical decision: 4-letter words and pronounceable
   non-words (32 of each, 16 per side) flashed for 150 ms, inner edge 2° from fixation, letters
   about 0.9° high. A digit replaces the fixation cross during each flash; on every fourth trial
   the student reports it (a fixation check). J = word, F = not a word (or tap). Six practice
   trials. Results: word accuracy per half-field, right minus left, non-word accuracy, median
   correct RTs, digit checks, measured flash length. Then six questions.
3. **Test the patient** (16 marks). A model of W.J. written only from the 1962 text. Eight required
   tests (R1–R8), each with a prediction that locks when the test is run, plus 17 optional
   Explore tests covering the paper's other findings. Card choices are random draws at the
   paper's rates: shape, left field, left hand p = 0.5 (30 points above a chance of 20%);
   colour, left hand, and shape, right hand, p = 0.2. Then seven questions.

**Submission.** Nothing is sent anywhere. On the Submit page the student downloads
`splitlab_<roll>.json`, or copies a submission code (gzip + base64; plain base64 where the
browser lacks CompressionStream), and uploads it where the teacher says. A check number
(a hash of the work, not of timestamps) is shown for the student to write in the booklet.

**Marking.** The answer key is **not** in this page. The teacher marks with `grader.html`
(kept off this site), which re-scores every item from the raw data in the file, checks the
check number, and exports a CSV. The check number only shows that a file was edited after the
lab made it; it is not security (the seal word is in this page).

**Exam password:** `callosum` (case and spaces ignored), printed on page 1 of the question
paper. Change `EXAM_PASSWORD` in `index.html` and `\exampw` in the booklet preamble. It stops
students starting before the exam; it is not security.

**Saving:** work is kept in the browser's local storage as the student goes, so a reload or a
closed tab loses nothing (re-enter the same name, roll number and password). Another roll number
on the same browser starts fresh.

**Testing:** add `?fast=1` to the address for 16 trials instead of 64. Files made in test mode
are flagged by the grader and lose the 2 full-run marks. Press "start fresh" afterwards.

**Devices:** Part 2 needs about 4 cm of screen either side of the centre at 50 cm; the lab
checks this. Laptops are best; phones work held sideways at about 30 cm. Large type (Atkinson
Hyperlegible), no sound, no flashing apart from the 150 ms words.

## Publishing on GitHub Pages

1. Create a public repository named `split-lab`.
2. Upload `index.html`, `README.md`, the `lib/` folder and the hidden `.nojekyll` file.
   **Do not upload `grader.html`.**
3. Settings → Pages: deploy from branch `main`, folder `/ (root)`.
4. The lab appears at `https://rakesh-sengupta.github.io/split-lab/`.

## Credits

jsPsych 7.3.4 (de Leeuw, 2015, *Behavior Research Methods* 47, 1–12; MIT licence, in `lib/`).
Patient model after Gazzaniga, Bogen & Sperry (1962). Divided-visual-field method after the
tachistoscopic half-field tradition the paper uses.
