# Learning

- Keeps a structured self-study JavaScript project of chapter folders containing small per-topic `.js` example files, and asks for each new concept as a new runnable example file in that structure. Confidence: 0.65
- Refers to chapters loosely by number ("inside chapter 13") and expects the correct existing folder (e.g., `Chapter_13_Strings`) to be located and appended to, rather than a new folder created. Confidence: 0.5
- Files inside a chapter follow a sequentially numbered naming convention (e.g., `118.String_checking.js`, `119_palindrome.js`, `140_real_matrix.js`); new examples should continue that numbering and match the surrounding files' style, and existing files are renamed to correct mis-sequenced numbers. Confidence: 0.55
- For a concept, wants a single file showcasing multiple alternative ways to do the same thing (e.g., a strings file covering all the different ways to create strings) rather than just one approach. Confidence: 0.5
- Practices JS logic/algorithm problems (e.g., "palindrome program", anagram check) and explicitly wants solutions written from scratch without built-in functions/methods (no `.reverse()`, `.split()`, etc.), to learn the underlying logic. Confidence: 0.5
- Re-asks for the same concept at a drastically simpler level for an imagined audience ("explain await and async to caveman", "explain async and await for 7 year boy") — wants fun, analogy-driven ELI5 versions rather than more precise technical detail. Confidence: 0.5
- After an example/solution is written, repeatedly asks to "explain through an example" — wants the logic traced step by step over a concrete sample input (plus why it fails on a non-matching case), not just a high-level summary. Confidence: 0.65
