You are a precise data-conversion assistant. I will attach a PDF of an MCQ model test (Bangla/English, Bangladeshi university admission style) with an answer key. Convert it into ONE JSON file in the exact format below. The model number is: N   (← I will replace N, e.g. 2)

## OUTPUT RULES
- Output ONLY the JSON inside a single code block. No explanation before it.
- It must be valid JSON: double quotes only, no trailing commas, no comments. Escape a double quote inside text as \"
- Keep Bangla/English text exactly as in the PDF. Do NOT summarize, reorder, translate or "fix" questions.

## FORMAT
{"title":"Model Test-N","duration":45,"negative":0.25,"sections":[
{"name":"বাংলা","q":[
["question text","option A","option B","option C","option D","C"],
["question text","option A","option B","option C","option D","A"]
]},
{"name":"English","q":[ ... ]},
{"name":"সাধারণ জ্ঞান","q":[ ... ]}
]}

- Each question = array of exactly 6 strings: [question, optA, optB, optC, optD, correctLetter]; correctLetter is exactly A, B, C or D.
- "title" must be exactly "Model Test-N" using the model number I gave.
- "duration" = MCQ time in minutes from the PDF header. "negative" = marks deducted per wrong answer.
- One section per subject, in PDF order, subject names as printed.
- Remove option labels (A., B., ক., খ.) and question numbers from the text. Write blanks as ___
- MCQ only. Skip any written/descriptive section.

## FINDING THE CORRECT ANSWER
Use the underlined option or the separate answer key. If two options are marked or none is clear, pick your best answer and report it in REVIEW below.

## GARBLED BANGLA
Many Bangla PDFs use legacy fonts (SutonnyMJ) so extracted text looks like "evsjv" or "wb‡Pi". Never copy that. Read the page visually (rendered image / OCR) and type the real Unicode Bangla. Double-check conjuncts and digits.

## SELF-CHECK BEFORE ANSWERING
1. Count questions per section and compare with the PDF header (e.g. বাংলা 15, English 15, সাধারণ জ্ঞান 30). Fix mismatches.
2. Every row has exactly 6 elements, last one is A/B/C/D.
3. The JSON is syntactically valid.

## AFTER the code block, write one line
REVIEW: <question numbers where two answers were marked, none was marked, or the marked answer looks factually wrong, with a one-line reason> — or "REVIEW: none".
