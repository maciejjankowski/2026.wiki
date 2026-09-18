# Sep 2026

* [Fine-tuned GLiNER for Reddit NER](https://www.petervijeh.com/projects/reddit-ner) - Distilled a cheap local GLiNER (459M) entity extractor from Gemini-labeled data instead of paying per-call for a big model ($9 labels + $2.50 GPU, 0.83 F1). Check someday whether the same label-once-distill-forever pattern fits Zbigniew dossier entity extraction or any other repeated-extraction task, instead of calling a full LLM every time.
