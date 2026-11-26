# Remaining work, from here to a submittable thesis

Written 2026-11-17. This is the one list of what is still open. It replaces
nothing: `CLAUDE.md` section 7 holds the same items in less detail and should
be kept in step with this file. When something is done, delete its entry here
and there rather than marking it done.

## 0. First, make sure you are reading the current thesis

Until 2026-11-17 at about 15:00 the GitHub remote was 29 commits behind this
working copy, at `5e08f98` of 2026-11-14. Everything written between those two
dates existed only on this machine. Any copy pulled from GitHub or from
Overleaf before that push shows the thesis as it stood on 14 November, where:

- the abstract and the introduction argue the retired story, not the credit
  assignment spine settled on 2026-11-16,
- `2-1_related_work.tex` is `\paragraph` scaffolding with no prose,
- `7-1_discussion.tex` and `7-2_conclusion.tex` are empty files,
- the five chapter wrappers carry a publication header and the literal text
  "Placeholder. Who did what, factually, naming co-authors."

All of that is written in the current `master`. Before working from anything,
pull in Overleaf and rebuild there. The word counts are the quickest check:
background 4,777 words, discussion 1,889, conclusion 652, grokking wrapper
1,926, attention wrapper 951.

Current state of `master`: 233 pages, zero LaTeX errors, zero overfull hboxes,
zero duplicate labels, 203 bibliography entries all cited, one `??` (item 14
below).

## 1. Needs the author and nobody else

These cannot be delegated, drafted or guessed. They are in rough order of how
long they take.

1. **The title page. Fill the faculty's Word form, and only that.**
   `figures/Titelblatt_E_POV2011.doc` is the faculty's original and is in the
   repository beside the PDF. Fill it in Word, export it to PDF, and replace
   `figures/Titelblatt_E_POV2011.pdf`. `main.tex` includes that file with
   `\includepdf` and needs no change.

   Do not reproduce the form in LaTeX. It was tried on 2026-11-17 and
   reverted the same day on the author's instruction: the faculty can see
   that the page is not their form, and a thesis can fail on that. The
   warning is also written into `main.tex` above the `\includepdf` line.

   The form asks for five things. The title, which `main.tex` holds at
   `\thesistitle`. Your first name written out in full. The place of
   citizenship and canton, or the nationality with "aus" if you are not
   Swiss. The Promotionskommission, with the supervisor annotated "(Leitung
   der Dissertation)", which the faculty requires to match the Milestone PhD
   Committee exactly. And the year of graduation, which the faculty sets when
   the assembly approves the thesis. Until it is filled, page 1 of the PDF
   prints the blank form with its instruction balloons.

2. **The title itself.** The working title is "The Learning Rule Decides How
   Much of a Network Carries the Computation", subtitle "Credit Assignment,
   and What a Task Leaves Open in a Trained Network", set in `main.tex` at
   `\thesistitle`. Alternatives are in `05_thesis_concept.md`. The title is
   also quoted in the first line of `preface.tex` through `\thesistitle`, so
   changing it is one edit.

3. **The five contribution statements.** Three are reconstructions and say so
   in a `TODO(author)` comment: grokking, CNA, and the survey. Two are not:
   the attention statement is copied from the arXiv version's own
   contributions section, and the bounded statement follows the paper's.
   What each currently claims:

   | Chapter | Claimed share | Source |
   | --- | --- | --- |
   | `3-1` survey | shared first with Benjamin Meyer, project originated with you | reconstruction |
   | `4-1` grokking | first author, posed the question, designed and ran everything, propositions with Pau | reconstruction |
   | `4-2` attention | shared first, **Matteo Saponati led the work**, maths by Matteo and Pau, experiments by you | the paper's own statement |
   | `5-1` bounded | first author, conceived and ran it | the paper's own statement |
   | `6-1` CNA | first author, implemented and ran it, von der Malsburg contributed the theory | reconstruction |

   Read all five. The attention one already says your colleague led the work
   and did the mathematical analysis with Pau; confirm it reads the way you
   want it to, because it is the one a reader will check hardest against a
   shared first authorship.

   One reviewer found the survey statement advocative in two places,
   "initiated the survey independently" and the two separate sentences saying
   attribution is unclear.

4. **The acknowledgements, drafted on 2026-11-17 and needing your eye.**
   `sections/0-3_acknowledgements.tex` was a one word placeholder and now
   states the funding and the two groups: two DIZH fellowships, the first
   awarded to Thilo Stadelmann with the author holding the doctoral position
   it financed and the second awarded to the author, and the work carried out
   mainly in Machine Perception and Cognition at the Centre for Artificial
   Intelligence of the ZHAW School of Engineering and partly at the Grewe Lab
   of the Institute of Neuroinformatics. Personal thanks stay in the preface,
   which already names Thilo, Benjamin Grewe, Giacomo Indiveri, the
   co-authors and the family, so the two pages do different jobs. Three
   things to check, all marked in the file: the expansion of DIZH, which is
   the preface's own and was never checked against the DIZH's English name,
   since their German page never expands the acronym; the group and centre
   wording; and whether the institute is written "of" or "for"
   Neuroinformatics, where the lab's own site and the University of Zurich
   disagree. The preface's funding paragraph now overlaps this page and could
   be shortened, which is your call because it is your voice.

   If you would rather have one page than two, this one folds into the
   preface after its DIZH paragraph.

5. **The declaration of originality.** `sections/9-1_declarations.tex` holds a
   placeholder on purpose. The faculty prescribes the wording and usually
   supplies a form. Check whether the signed sheet is bound in, submitted
   separately, or both. Check the same for the generative AI declaration,
   which is currently written in our own words.

6. **The publication status lines.** `sections/0-4_publications.tex` prints a
   status per entry ("Published, shared first author" and so on). Check each
   against the published record.

7. **Two bibliography fields.** `references/manual.bib` has `pages = {34}` for
   `acu_survey`, which may be a JAIR article number rather than a first page.
   The CNA and Hounsfield entries still carry venue `TODO`s. Corrections go in
   `references/overrides.toml`, never into `merged.bib`.

## 2. Blocked on a manuscript

8. **Three papers are not final:** COGITAO, grokking and the world model
   paper. Each is re-imported with one command, which replaces the vendored
   directory and reruns the splitter, the figure converter, the bibliography
   merge and both checkers:

   ```bash
   uv run --no-project python scripts/reimport.py <slug> <path to the paper>
   ```

   A re-import that changes the paper's structure fails a check, which is the
   design. Copy the directory holding the `.tex`, not the repository around it.

9. **After any re-import, re-check every number in the frame.** The frame
   quotes the manuscripts in the abstracts, the introduction, the chapter
   summaries, the discussion and the conclusion. That check was last run on
   2026-11-16 and caught six errors, two of them serious. It is not optional
   and it is not something the build catches.

10. **The world model paper is not submitted.** Its publication box says "In
    preparation". When it goes out, update the box, `references/manual.bib`
    and the chapter introduction, which also says so.

11. **The CNA bibliography is converted, not real.** Its 52 references were
    reconstructed from `\bibitem` strings, so authors and titles are as good
    as a formatted string allows. Ask the co-authors for the original `.bib`
    and re-merge.

## 3. Frame work, once the framing is settled

12. **The spine is settled, and this item is closed.** The thesis argues
    credit assignment, set on 2026-11-16, recorded in `05_thesis_concept.md`
    and confirmed by the author on 2026-11-17. Every frame file is written to
    it, so no frame prose is owed. The item stays here for one reason: if the
    spine ever moves, the work is a rewrite of both abstracts, the
    introduction, the eight background sections, five chapter introductions,
    five chapter summaries, the discussion and the conclusion, in that order,
    with a critique pass at each level as `07_writing_plan.md` sets out. That
    is two to three days, and it should be said out loud before it starts.

13. **A full read of the rendered PDF, by the author.** I have read it once,
    which caught the margin citations overprinting the chapter openings, a
    factual inversion in the conclusion and a duplicated bibliography entry.
    An author's read catches a different class of thing, above all whether the
    chapter introductions say what you want said about your own work.

## 4. Submission mechanics

14. **One `??` on page 95**, upstream and not fixable from here.
    `attention:eq:weight-update-bilinear-form-prediction` exists only in the
    rebuttal variant of the self attention project, which the thesis does not
    import. Either reword the sentence in the vendored paper with Matteo's
    agreement, or accept one hole. Decide before submission rather than at it.

15. **Overleaf has never been built.** Four of the five risks are ruled out:
    no script runs at build time, all 56 generated files are committed, no
    graphics file is untracked, and case sensitivity is settled because this
    machine is Linux. What is left is the TeX distribution. This builds with
    TeX Live 2023 and biber 2.19, and Overleaf's biber has to match its
    biblatex or biber refuses to run. Set it in the Overleaf menu, build once,
    then delete this item.

16. **Appendix B has no running heads on recto pages.** Cosmetic, reported,
    not fixed.

16a. **Margin citations no longer overprint the margin contents.** Fixed on
    2026-11-17, after the author read the first page of the introduction,
    printed page 3 in the build of that morning, and found a margin note
    printed across a margin contents line. The first page of the background
    had the same fault. Printed page 3 was PDF page 25 there, because the
    front matter runs on roman numerals and the form and the half titles
    come first, and both numbers move whenever a chapter changes length.
    Report a page by its printed number, which is what the reader sees, and
    convert it to a PDF page with `pdftotext` at the time. The rule and the check
    that holds it are in `CLAUDE.md` section 6. Run
    `scripts/check_layout.py --overprint` after any change to the margin.

17. **Six margin notes read "Sager et al. (2026)" with no disambiguating
    suffix.** Cosmetic, from three 2026 papers by the same first author.

## 5. Order

The only hard dependencies are these. Items 8 and 9 come before item 13,
because a re-import moves numbers the read would otherwise check twice. Item
12 comes before everything in section 3, since a change of spine throws away
the prose. Everything in section 1 is independent of everything else and can
be done in any order, including today.

## 6. Done means

A PDF that builds on Overleaf with zero LaTeX errors, zero duplicate labels,
no `??` other than the one accepted in item 14, a filled title page, five
contribution statements the author stands behind, the faculty's declaration
wording, and every number in the frame checked against the manuscript it came
from after the last re-import.
