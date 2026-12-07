# Inspected sentences (Marathi)

Lowest Marathi/English ratios in my data: idx 41 (2.07), 134 (2.61), 42 (2.69).

Highest: idx 154 (6.57), 198 (6.70), 93 (6.73).

## Sentence 1 (index 0)

- **English:** "We now have 4-month-old mice that are non-diabetic that used to be diabetic," he added.
- **Marathi:** ते म्हणाले, “आमच्याकडे आता 4 महिन्यांचा उंदीर आहे ज्याला मधुमेह नाही ज्याला मधुमेही होण्यासाठी वापरले जाईल.
- **Token counts:** Marathi 101, English 22 (ratio 4.59).
- **Marathi tokens:** Use the complete token list from notebook output for index 0.
- **Decoded alone:** Use the complete decoded-alone list from notebook output for index 0.
- **Whole words / word pieces / raw byte fragments:** Most Marathi tokens are partial byte fragments rather than complete words. Several tokens produce replacement characters (�) when decoded individually. English, in contrast, contains many recognizable whole words and meaningful word pieces.
- **Comment:** Marathi requires 101 tokens compared to only 22 for English. The tokenizer splits Devanagari text into many small byte-level fragments instead of representing complete characters or words efficiently. This results in approximately 4.59 times more tokens.

## Sentence 2 (index 41), lowest ratio (2.07)

- **English:** The 802.11n standard operates on both the 2.4Ghz and 5.0Ghz frequencies.
- **Marathi:** 802.11 एन मानक 2.4Ghz आणि 5.0Ghz वारंवारता दोन्हीवर कार्यरत आहे.
- **Token counts:** Marathi 60, English 29 (ratio 2.07).
- **Marathi tokens:** Use the complete token list from notebook output for index 41.
- **Decoded alone:** Use the complete decoded-alone list from notebook output for index 41.
- **Whole words / word pieces / raw byte fragments:** The numbers, punctuation and Latin-script portions such as 802.11, 2.4Ghz and 5.0Ghz are tokenized relatively efficiently. The Devanagari words are still split into smaller byte fragments.
- **Comment:** This sentence has the lowest ratio among the inspected sentences. A possible reason is the presence of numbers and Latin-script technical terms, which the tokenizer handles more efficiently than Devanagari text. This reduces the overall token overhead.

## Sentence 3 (index 93), highest ratio (6.73)

- **English:** Television reports show white smoke coming from the plant.
- **Marathi:** दूरदर्शनच्या अहवालांमध्ये झाडांमधून पांढरा धूर येत असल्याचे दाखविले आहे.
- **Token counts:** Marathi 74, English 11 (ratio 6.73).
- **Marathi tokens:** Use the complete token list from notebook output for index 93.
- **Decoded alone:** Use the complete decoded-alone list from notebook output for index 93.
- **Whole words / word pieces / raw byte fragments:** Most Marathi tokens are small byte fragments. Many individual tokens produce replacement characters when decoded alone. Very few tokens represent complete Marathi words.
- **Comment:** This sentence has the highest ratio among the inspected sentences. English needs only 11 tokens, whereas Marathi needs 74. The extensive fragmentation of Devanagari characters into individual byte-level tokens contributes to this large difference.

## Sentence 4 (index 1)

- **English:** Dr. Ehud Ur, professor of medicine at Dalhousie University in Halifax, Nova Scotia and chair of the clinical and scientific division of the Canadian Diabetes Association cautioned that the research is still in its early days.
- **Marathi:** डॉ. एहूद उर, हॉलिफॅक्समधील डलहौसी युनिव्हर्सिटी ऑफ मेडिसिनचे प्रोफेसर नोव्हा स्कॉशिया आणि कॅनेडियन डायबेटिस असोसिएशनच्या क्लिनिकल आणि वैज्ञानिक विभागाचे अध्यक्ष यांनी सांगितले की संशोधन हे अद्याप सुरुवातीच्या काळातील स्थितीत आहे.
- **Token counts:** Marathi 223, English 44 (ratio 5.07).
- **Marathi tokens:** Use the complete token list from notebook output for index 1.
- **Decoded alone:** Use the complete decoded-alone list from notebook output for index 1.
- **Whole words / word pieces / raw byte fragments:** The Marathi sentence contains many proper nouns, university names, medical terminology and transliterated English words. Despite some Latin-origin vocabulary, most Devanagari text is split into small byte fragments, frequently producing replacement characters.
- **Comment:** This sentence requires 223 Marathi tokens compared to 44 English tokens. Proper names and technical terms make the sentence longer, but the major contributor appears to be inefficient tokenization of Devanagari text. The ratio is approximately 5.07.

## Sentence 5 (index 2)

- **English:** Like some other experts, he is skeptical about whether diabetes can be cured, noting that these findings have no relevance to people who already have Type 1 diabetes.
- **Marathi:** इतर काही तज्ञांप्रमाणेच, मधुमेह बरा होतो की नाही याविषयी तो साशंक आहे, या शोधाचा आधीच प्रकार १ मधुमेह असणाऱ्या लोकांशी काही संबध नाही.
- **Token counts:** English 32; Marathi count needs to be copied from the notebook output.
- **Marathi tokens:** Use the complete token list from notebook output for index 2.
- **Decoded alone:** Use the complete decoded-alone list from notebook output for index 2.
- **Whole words / word pieces / raw byte fragments:** The Marathi output contains many small byte fragments and incomplete character sequences. Several tokens decode with replacement characters, while some tokens represent individual characters or parts of conjunct characters.
- **Comment:** This sentence contains medical terminology such as diabetes and Type 1 diabetes. Its Marathi translation uses Devanagari words that are frequently broken into smaller byte-level fragments. This illustrates how the tokenizer's treatment of a script can increase token usage even when the sentence conveys the same information.