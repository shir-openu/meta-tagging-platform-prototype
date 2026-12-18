# Meta-Tagging Platform — prototype

How well does a definition fit the way a field uses a concept? Choose papers, compare competing definitions and inspect the source passages behind individual cases. Changing the papers can change the ranking.

[Open the platform](https://shir-openu.github.io/meta-tagging-platform-prototype/) · [Choose a concept](https://shir-openu.github.io/meta-tagging-platform-prototype/define/?lang=en) · [Method and limitations](https://shir-openu.github.io/meta-tagging-platform-prototype/method.html) · [עברית](https://shir-openu.github.io/meta-tagging-platform-prototype/index-he.html)

## What you can score

Three concepts have benchmark data. Together their boards contain **770 case records**. Of these, **415** have both a positive or negative source label and at least one binary verdict. Each definition is scored only on the eligible cases it answers. These totals describe the [6 October 2026 data snapshot](https://github.com/shir-openu/meta-tagging-platform-prototype/tree/bec3cf3676f9138dfa755f86975f0bf3ea4231c5/data).

| Board | Source papers | Papers contributing to scores | All cases | Eligible cases (positive / negative) | Definitions incl. controls | Cases per score¹ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| [Art](https://shir-openu.github.io/meta-tagging-platform-prototype/define/?lang=en&concept=art&see=definitions) | 60 | 29 | 702 | 355 (285 / 70) | 13 incl. 3 controls | 355 |
| [Game](https://shir-openu.github.io/meta-tagging-platform-prototype/define/?lang=en&concept=game&see=definitions) | 10 | 10 | 53 | 48 (32 / 16) | 15 incl. 3 controls | 43–48 |
| [Consciousness](https://shir-openu.github.io/meta-tagging-platform-prototype/define/?lang=en&concept=consciousness&see=definitions) | 7 | 6 | 15 | 12 (7 / 5) | 10 incl. 1 control | 4–12 |

¹ With every contributing paper included. You can select any paper in the picker. A paper without verdicts for the chosen board leaves the existing scores unchanged. The table counts each case once per board, regardless of how many definitions answer it.

**Art illustrates why the counts differ.** Of 702 cases, 590 have a positive or negative label and 112 are undecided. Each definition has 439 binary verdicts, including 84 on undecided cases. The intersection contains 355 cases. The other 235 labeled cases have no verdicts. The [14 suggested art criteria](data/criteria.json) help formulate definitions and have no individual benchmark scores.

**Game** illustrates unequal coverage. The family-resemblance account answers 43 of 48 cases. Compare definitions on the same cases before interpreting a difference in score.

**Consciousness** has seven source papers. One supplies a definition and no cases. Seven of nine non-control definitions make no errors on the cases they answer. The available evidence leaves several disputed cases undecided, so this tie cannot establish which account is correct.

## Corpus and search

| What is counted | Snapshot | How to read it |
| --- | ---: | --- |
| [Corpus behind the term index](data/term_corpus.json) | 1,698 papers | The build read 1,714 records and excluded 16 withheld records. |
| [Paper-picker index](data/paper_index.json) | 1,754 records | The picker also includes board papers missing from this index. Its contents differ from the term index. |
| [Concept registry](data/concepts.json) | 22,920 entries | 3 marked `ready` and 22,917 marked `corpus`. |
| [Term-to-paper index](data/term_corpus.json) | 32,051 keys | The browser merges these keys with the registry and filters inactive entries. |
| [Active search keys](data/sense_index_report.json) | 30,497 | The build counts distinct normalized keys after filtering. Multiple labels can share one key, so the picker can show a different number of entries. |
| [Linked showcase pages](data/showcase_pages.json) | 1,673 pages | The [showcase](https://shir-openu.github.io/meta-tagging-showcase/corpus.html) lists 1,161 full-text pages and 512 pages with tags and a link. |

These inventories overlap. A term may lead to papers, a source passage or several attested uses without having a scored board. Where multiple papers supply evidence, readers can check which uses their wording covers. That exercise has no independently labeled negative set and cannot yield a benchmark score. The picker displays all matching boards and up to 300 other matches at a time.

## How to read a score

The browser treats a definition as a classifier. For each selected case, the source label records what the paper asserts. The verdict records whether the definition admits the case. The **Matthews correlation coefficient (MCC)** uses all four cells of the confusion matrix, including true negatives.

1. Keep cases from the selected papers with status `P` (positive) or `N` (negative). Exclude `U` (undecided).
2. For case index `i`, read `verdicts[definition_id][i]`. A `1` admits the case and a `0` rejects it. **Skip `-`**. It can indicate missing judgment or abstention. Counting it as rejection changes the result.
3. Count TP, FP, FN and TN on the remaining cases. Record how many cases the definition answered.

```text
MCC = (TP*TN - FP*FN) / sqrt((TP+FP)(TP+FN)(TN+FP)(TN+FN))
```

A zero denominator leaves MCC undefined. This happens if either the labels or the predictions contain only one class. The board omits rows with undefined MCC.

| Board data | Calibration ID in verdicts | Full-board MCC |
| --- | --- | ---: |
| [Art](data/) | `circular` | +0.983 |
| [Game](data/game/) | `label-copy` | +1.000 |
| [Consciousness](data/consciousness/) | `label_copy` | +1.000 |

Art uses the deliberately circular “whatever people call art”. The other controls copy source labels. **Do not interpret a ranking if the control is missing, undefined or below 0.90.** Passing calibration checks consistency. Poor controls that outperform published accounts can still reveal a corpus with too few discriminating cases. Controls and definitions marked `disqualified` or `not-point-identified` are excluded from the recommended list.

## Reproduce the scores

The static site computes scores in [JavaScript](js/score.js) from exported cases and verdicts. To run the site locally, start `python -m http.server 8000` at the repository root and visit [localhost:8000](http://localhost:8000/). The published data support recalculation of scores. Rebuilding the upstream corpus requires additional project files.

The [Python reference scorer](reference_scorer.py) uses the standard library. Its command-line check targets **art**.

```bash
python reference_scorer.py data
```

To verify all **38 definition rows**, run the following Python code from the repository root. It checks the four cell counts and MCC at the stored precision for each row.

```python
from reference_scorer import load, score

for folder, control, decimals in [
    ("data", "circular", 3),
    ("data/game", "label-copy", 4),
    ("data/consciousness", "label_copy", 3),
]:
    cases = load(folder, "cases")
    verdicts = load(folder, "verdicts")
    definitions = load(folder, "definitions")
    for row in definitions:
        result = score(row["id"], verdicts, cases)
        stored = row["published"] if isinstance(row["published"], dict) else row
        target = stored.get("mcc", stored.get("score"))
        assert all(result[k] == stored[k] for k in ("tp", "fp", "fn", "tn")), row["id"]
        assert round(result["mcc"], decimals) == target, row["id"]
    check = score(control, verdicts, cases)["mcc"]
    assert check is not None and check >= 0.90
    print(folder, len(definitions), "rows verified, calibration", round(check, 3))
```

### Reading the exported files

Each board provides `papers.json`, `cases.json`, `definitions.json` and `verdicts.json`. Art and game also provide JSON Lines for cases and definitions. Their published metrics are nested in `published`. Consciousness uses a Boolean `published`, with `score` and the four counts at the top level. Its stored `skipped` includes undecided cases. For coverage among labeled cases, apply the filters above.

Some descriptions in the original [art](data/manifest.json), [game](data/game/manifest.json) and [consciousness](data/consciousness/manifest.json) manifests refer to earlier builds. The per-board records determine the counts here. In particular, the registry lists seven scored papers for consciousness and spells the control `label-copy`. The browser counts contributing papers from `n_scored > 0` and resolves that board’s control to the actual `label_copy` row. See also [the machine-readable guide](llms.txt).

## Limits of inference

- One coder labeled the cases. The separate study of agreement when applying definitions does not establish independent reliability for the case labels.
- Compare scores within a single coding run and on matched cases. Changing the instructions alone can materially change MCC. Comparisons across the three boards or with a separate reader judgment run are unsupported.
- The leading art confidence intervals overlap. A numerical lead alone does not establish superiority. The art manifest describes 95% percentile intervals based on 2,000 bootstrap resamples of **papers**. The example above checks point estimates only. Game and consciousness have no corresponding published intervals.
- The corpus deliberately favors contemporary work. Few negative cases can favor broad definitions. The small game and consciousness samples limit conclusions.
- Seven art papers contributing 98 of the 355 scored cases have empty source URLs. Their quotations were checked against stored text according to the project, but readers cannot independently verify them from this site alone.
- A source passage, an editorial gloss and a proposed definition have different roles. The art board’s summaries of published positions use the project’s wording. Consult the attribution and original passage before quoting a definition.

## Attribution and reuse

Shir Sivroni · The Open University of Israel. The tag layer is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Authors and publishers retain their rights to paper text. Preserve citations and any `proposed_by` and `proposed_on` fields when reusing definitions. The visual shell derives from [PrimingToolbox](https://github.com/shir-openu/PrimingToolbox).

The optional Princeton WordNet 3.0 layer is off by default. It covers **2,624 registry terms** with 8,354 term–synset matches. WordNet counts as one provider and leaves corpus evidence and benchmark eligibility unchanged. See the [coverage report](data/wordnet_fallback_report.md), [license notice](data/WORDNET_LICENSE.txt) and [provenance and hashes](data/external_definitions.wordnet.manifest.json). The [builder](build_wordnet_fallback.py) accepts `--wordnet-root /path/to/WordNet-3.0` and requires the parent project’s corpus and tools.
