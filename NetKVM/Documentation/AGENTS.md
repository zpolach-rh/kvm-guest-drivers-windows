# NetKVM documentation rules

## Content rules

The documents describe what the code does, as verified fact. They are not a
learning log.

* **Concise and technical.** Say what the code does, with the symbol that
  shows it. Short examples are welcome when they save explanation; skip
  padding, tutorials, and commentary about the document itself.
* **Only verified statements.** Every factual statement names the symbol in
  the code that shows it. Check it against the source: code, INF
  (`netkvm-base.txt`), and the linked specification. Numbers, defaults, and
  names are copied from the source, not remembered. Do not use
  hedged wording ("probably", "seems", "inferred") in a document. If something
  cannot be verified, leave it out.
* **No explanations for the author.** Background that was explained in a
  conversation to help the author understand the code does not belong in the
  document. Include a clarification only if a typical contributor needs it
  to read the code correctly. Put name clashes and aliases in
  [VOCABULARY.md](VOCABULARY.md).
* **Open questions stay outside the documents.** Unresolved or unconfirmed
  items are kept in working notes outside the repository. When an item is
  resolved, write the result as a fact.
* **No rationale or history.** Describe how the code works, not why it was
  written that way or who changed it. Do not cite commits or authors.
* **Link to specifications instead of restating them.** For NDIS and VirtIO
  semantics, link the Microsoft or VirtIO page and describe only what NetKVM
  does.
* **One topic per document.** Link to another document instead of repeating
  its content.
* **Conditions as C expressions (mandatory).** Write every comparison of a
  symbol with a value or another symbol with the C operators `==`, `!=`, `<`,
  `<=`, `>`, `>=`, and combine conditions with `&&`, `||`, `!`. Do not describe
  them in words: write `bAnyLayout == true`, `bRxSeparateTail != 0`,
  `TotalAllocationsPerBuffer > 1`, `tail == 0`, not "is true", "is not 0",
  "greater than 1", "is zero", "nonzero", "is set", "is clear", or "above". Use `=`
  only for an assignment or a value (`ReserveForHeader = 0`,
  `NumberOfInterruptMessages = 1`).
* Write documents in English.

Before finishing a document, check that every linked file exists and that
every named symbol appears in the linked file.

## Terminology

Use the canonical terms from [VOCABULARY.md](VOCABULARY.md). Mention the code
name (for example `CPUPathBundle`) when the text is about code. When you add a
new term, an alias, or find an ambiguous name, record it in the vocabulary in
the same change.

## Links from documentation to source code

VS Code's Markdown Preview opens a source link at the start of the file. Every link to a local source or header file in a NetKVM documentation page must therefore identify the exact function, method, type, variable, or macro to look for. Put the identifier immediately next to the link, or in the same table row in a clearly labeled symbol column. For example:

```markdown
`ParaNdis_FinishInitialization` in [ParaNdis_Common.cpp](../Common/ParaNdis_Common.cpp)
`NdisPollHandler::Register` in [ParaNdis_Poll.cpp](../wlh/ParaNdis_Poll.cpp)
```

Verify each identifier in the linked file before adding or changing the link. When a paragraph covers multiple steps in one file, name each relevant entry point or select one and explain why it is the starting point. Use qualified method names where needed to disambiguate. Do not use vague link labels such as "setup" or "implementation" without an adjacent identifier.

Keep links relative and avoid line-number anchors (`#L...`) and browser text fragments: they are unstable or do not work consistently in VS Code Markdown Preview. Do not claim that a file link jumps directly to a symbol. Links to diagrams, other documents, specifications, and whole project files can point to the file without a code symbol.
