# Academic Writing Prompts

Detailed prompts for academic sentence revision, a Chapter 2 review of related literature and studies, and a Chapter 3 research methodology. These are long-form workflows with source-integrity checks, section requirements, output formats, and context fields—not shortened prompt summaries.

![How to use a prompt: get the collection, open a full Markdown prompt, add the requested context, and verify the response](docs/images/how-to-use.svg)

## Prompt catalog

| Prompt | Use it for |
| --- | --- |
| [Full academic revision protocol](prompts/academic/academic-line-editor.md) | Editing a sentence or passage with detailed rules for tone, evidence, paraphrasing, frameworks, citations, and author checks. |
| [Full Chapter 2 writer](prompts/academic/literature-review-writer.md) | Building a thematic Review of Related Literature and Studies from verified sources, with a source matrix, discussion paragraphs, and synthesis. |
| [Full Chapter 3 writer](prompts/academic/methodology-drafter.md) | Drafting research design, respondents, sampling, instruments, procedures, ethics, and analysis from Chapter 1 and the SOP. |

## Use the full prompt

### Clone or download

Install Git, open a terminal, and run:

```powershell
git clone https://github.com/RugerDiv/academic-writing-prompts.git
cd academic-writing-prompts
```

To update your local copy later, run this from inside the `academic-writing-prompts` folder:

```powershell
git pull origin main
```

Without Git, open this repository on GitHub and choose **Code > Download ZIP**.

On Windows, run these Git commands in PowerShell or the VS Code integrated terminal; in VS Code, choose **File > Open Folder** and open `academic-writing-prompts`. On Android with Termux, install Git with `pkg update` and `pkg install git`, then run the same clone and update commands from the Termux shell. This collection contains Markdown files only; it has no app to install or run.

### Use a prompt

These are Markdown templates, not an application or citation database; there is nothing to install or run.

1. Open `prompts/academic/` and choose the full revision, Chapter 2, or Chapter 3 prompt from the catalog.
2. Open the `.md` file and copy all of it. Do not copy only the short description in this README.
3. Paste the complete prompt into a new AI chat and fill in its study brief. For Chapter 2, provide the actual studies or verified source matrix. For Chapter 3, include Chapter 1, the SOP, confirmed sample details, and the required method.
4. Review every claim, citation, method, law, and formatting choice against the original source and the institution's instructions before using the draft.

The Chapter 2 and Chapter 3 prompts use placeholders for details that must come from the researcher's study. They do not invent sample sizes, citations, findings, permissions, approvals, or statistical results. Missing information should remain explicit rather than being filled with guesses.

## Important academic-integrity notes

- A citation must support the specific claim beside it. Check the original source, not only its title or an AI-generated summary.
- Preserve uncertainty when the evidence is limited; do not make a cautious claim sound certain to satisfy a style rule.
- Use the assignment's actual source date range and paragraph requirements. Do not repeat studies or create sources to meet a quota.
- The prompts do not promise or optimize for AI-detector scores. Detector scores are not reliable evidence of authorship.
- Verify institutional formatting, consent, ethics, privacy, and legal citation requirements for the actual jurisdiction and study.

## Related collections

See the [Prompt Collections index](https://github.com/RugerDiv/prompt-collections) for software, productivity, product-marketing, and chess prompts.

## License

Prompt text is released under the MIT License. See [LICENSE](LICENSE).
