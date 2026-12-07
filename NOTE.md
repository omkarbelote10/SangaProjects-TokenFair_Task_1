# Task 1 Analysis Note

**1. Worst language and by how much vs English?**

The worst language is Kannada. Its `ratio_vs_english` value is 6.88. It uses 194.38 tokens per sentence, while English uses only 28.26 tokens per sentence. This means Kannada requires approximately 6.88 times more tokens than English.

**2. Best language among the five, and why might that be?**

The best language among the five is Hindi, with a `ratio_vs_english` value of 4.35. It uses 122.90 tokens per sentence, which is the lowest among the five Indian languages tested. This might be because the tokenizer handles Hindi's text patterns relatively more efficiently.

**3. Do languages that share a script (Hindi and Marathi) behave similarly?**

Yes, to some extent. Both Hindi and Marathi use the Devanagari script. Their bytes per token are almost identical (2.77 for Hindi and 2.79 for Marathi). Their fragment shares are also relatively close (0.51 and 0.57). However, Marathi has higher fertility (6.73 compared to Hindi's 4.75) and uses more tokens per sentence (130.92 compared to 122.90). So, sharing a script does not necessarily mean identical tokenizer efficiency.

**4. What does the fragment share tell you about how the tokenizer handles that script?**

Fragment share represents tokens whose individual decoding contains a replacement character. A higher value means more tokens are incomplete fragments that cannot independently decode into valid text. For example, Marathi has a fragment share of 0.57, meaning 57% of its tokens contain such fragments. This suggests that the tokenizer frequently splits characters or their byte representations across multiple tokens.

**5. Concrete consequence on a phone if every message costs this many more tokens?**

A Marathi message requires approximately 4.63 times as many tokens as an English message. Since tokens are generated sequentially, this can increase generation time and computational requirements on a phone, potentially making responses slower and more expensive.

**6. One thing in your results that surprised you?**

I was surprised that Hindi and Marathi, despite sharing the same Devanagari script, have noticeably different fertility values (4.75 vs 6.73). Their bytes per token are almost identical, yet Marathi requires more tokens per sentence. This suggests that tokenizer efficiency depends not just on the script but also on language-specific word patterns and tokenization behaviour.