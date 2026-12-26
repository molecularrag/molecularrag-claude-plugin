# MolecularRAG

Work from your own books and documents in Claude. MolecularRAG reads the PDF and EPUB files you add at
[molecularrag.com](https://molecularrag.com), with their figures, tables, formulas and printed pages, and this
plugin teaches Claude how to use them for whatever you are doing (looking things up,
studying, teaching, writing, building something from a book): which tool fits a question,
a passage, a figure viewer, a knowledge graph explorer, an interactive study artifact
(calculators, simulators, draggable live figures, quizzes), an open-access textbook, an
exam or a new book, and how to cite the printed page.

## Use it

1. Add the plugin, then connect MolecularRAG from the plugin's **Connectors** tab. You sign in
   to your MolecularRAG account; the connector reads the books on that account plus curated
   open-access textbooks from MolecularRAG's catalog.
2. Start with a book every account can read: "Using the book Cell Membranes, why does a red blood cell burst in pure water? Show me the figure."
   Then ask about your own: "What does chapter 3 of my biology book say about
   membrane transport?", "Show me the figure on the sodium pump", "Open the concept graph for
   chapter 2", "Build an interactive calculator or live figure from chapter 5", "Quiz me on
   part 2 of my exam", "Find an open-access calculus textbook".
3. To add a book, ask Claude to add it: it gives you a link where you pick the file on your
   device (or queues an open-licence paper or repository). That page shows the price before
   anything is added.

## What it contains

- A skill, study-from-books: the guide Claude reads when you ask about your books.
- The MolecularRAG connector, the same one listed in the connectors directory.

It runs no code on your computer and stores nothing itself.

## Data

The plugin itself sends nothing. When you use it, Claude calls the MolecularRAG connector
with what each request needs: the name of the book, your question or the words searched,
the pages or figures asked for, study artifact specifications or requests, review card ratings,
exam outcomes, open-access book curation requests, or files you explicitly attach in chat for
a quote. MolecularRAG answers from your own books and its curated open-access catalog. See the
[privacy policy](https://molecularrag.com/privacy?lang=en).
