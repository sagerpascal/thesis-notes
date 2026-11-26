# Naturalness pass over the thesis owned prose, 2026-11-25

A conservative linguistic revision of every thesis owned file, for one thing
only: wording and sentence construction that reads as composed rather than as
written by a researcher reporting their own work. No scientific content, no
claim, no number, no citation, no hedge and no section order was changed.

What the pass is and is not. It is not proofreading, not polishing and not a
rewrite. The test applied to each sentence was whether a machine learning
researcher would plausibly write it in a paper, not whether a better sentence
exists. Sentences that already read naturally were left alone, including flat,
repetitive and stylistically unremarkable ones.

$152$ sentences changed across $11$ files, out of about $21{,}500$ words.

## What was not touched, and why

- **`imported_papers/**`.** Published text. `git status --porcelain --
  imported_papers/` returns nothing.
- **The reproduced floats** in `4-1_grokking.tex` and `5-1_bounded.tex`.
  They sit inside an `importedpaper` block and are published captions.
- **`preface.tex`.** Personal voice, not paper register. Applying the
  conventions of a machine learning paper to a page that thanks the author's
  family would be the wrong standard, and the brief asks for the existing
  authorial voice to be preserved.
- **The five contribution statements.** They are claims about who did what and
  are the author's to make. The survey's is marked `TODO(author)` and carries
  a note that one reviewer read it as advocative, which is still open.
- **`0-2_abstract_de.tex`.** Every change to the English abstract preserves its
  meaning, so the German translation stays accurate and was left as it is. If
  the English abstract is ever changed in substance, the German has to follow.
- **Headings.** Left as written, per the brief. Two are proposed at the end.

## The patterns the pass removed

Counted over the $152$ changes, the recurring sources of artificiality were:

1. **Announcing before delivering.** "The object measured throughout needs a
   name.", "The word carries two qualifications.", "Two results matter here.",
   "The contribution to the thesis argument is therefore twofold.", "Part of
   the result is uncomfortable.", "That single case carries more weight than
   its count suggests." A researcher states the thing; the announcement is
   what a generator adds in front of it. $19$ changes.
2. **The tacked on `, which is ...` gloss**, and relative clauses chained two
   deep. $17$ changes.
3. **Figurative verbs and idioms from outside the field**: "turned loose on",
   "comes through clean", "have teeth", "keeps the norm in check", "coaxed
   into producing", "had no hand in writing", "buys something else", "part
   company", "pins something in the flow", "sent people looking for". $16$
   changes.
4. **Abstract circumlocutions** where the plain noun exists: "a count of
   something whose meaning is settled", "the same shape of problem as",
   "a thing to be chosen", "the opening this thesis works in", "in a different
   substrate", "an account in which". $15$ changes.
5. **Pseudo-clefts**: "Most of what the probe then reports is", "The sentence
   this thesis leans on is", "The movement is in the yearly counts", "the
   mechanism is what connects it". $9$ changes.
6. **Balanced contrasts and `while X, Y`** joining results that are not
   opposed. $11$ changes.
7. **Redundant closers** that restate the sentence before them: "Fitting alone
   constrains very little.", "The failure is consistent across the
   architectures tested.", "Each such freedom pins something in the flow."
   $7$ changes.
8. **Meta-commentary on the writing itself**: "so they are worth separating",
   "and the claim should be stated narrowly", "and is introduced as such",
   "where it fails should be said before the measure is borrowed", "for a
   reason the fourth paragraph of this section sets out". $8$ changes.
9. **Appeals to an imagined reader**: "the ones a reader in 2026 thinks of
   first", "a reader with both chapters open will ask it first". $2$ changes.
10. **Journalistic register**: "The headline reads that", "the advertising of
    the day promised a saving without a cost", "which is the saving it is sold
    on". $3$ changes.
11. **Compressions that read as errors**: "only Nero distributes", "rescores
    what is left", "does not sort", "a sort of the survey's six gaps", "a
    survey that sets the stake", "cannot be scale moved", "three consequences
    follow that the chapter demonstrates", "Among the eight that concentrate
    the spread is modest". $12$ changes.
12. **Style guide breaches found on the way**: six uses of "establishes",
    which Section 3.7 lists as a verb larger than the evidence; "remarkable",
    which is on the banned list; "the loss never sees", which Section 3.6
    excludes; "a thirty first", where Section 3.3 wants `$31$`. $9$ changes.

## Verification

- Every `$...$` group, every `\cite` key and every `\label`, `\ref` and
  `\cref` name compared between `HEAD` and the working file, per file.
  Identical in all $11$ files.
- Every numeric token in the file, inside or outside maths, compared the same
  way. One was deliberately removed and one deliberately added:
  - **removed**: `$2026$`, from "which leaves out some of the recent
    commercial products, the ones a reader in $2026$ thinks of first". The
    year was part of the appeal to an imagined reader, not a measurement. The
    exclusion it described is kept, as "the best known recent commercial
    products", which is also what the section heading says.
  - **added**: `$31$`, replacing the words "a thirty first" in
    `4-1_grokking.tex`. Section 3.3 wants numbers in maths mode, and the
    introduction already writes this one as `$31$`.
- `scripts/check_prose.py`: $0$ hard, $21$ soft, down from $22$ soft before
  the pass.
- Zero em dashes, zero en dashes, zero banned words. The five semicolons in
  `sections/` are all inside the verbatim quotation of the attention paper's
  own contributions statement.
- Build: see the commit message for the page count and the gate results.

## Two places where the same fix fired twice

Both caught by `check_prose.py`'s duplication gate, which treats a twelve word
run shared by two thesis owned files as a copy rather than a coincidence.

1. Making the abstract say "unifies" for consistency with the conclusion
   produced a shared run of "the non gradient part of its own update, and that
   criterion unifies three mechanisms". The abstract now reads "the non
   gradient **term in** its own update", which is also the wording the
   discussion uses.
2. Two independent fixes to a trailing `which` clause, one in the grokking
   chapter and one in the discussion, converged on "under the intervention.
   The paper's limitations say the condition does not". The discussion now
   reads "The paper's own limitations concede that the condition does not
   account for it", which is the referring form Section 3.8 asks of the
   discussion.

## Heading suggestions

Headings were left as written. Two are worth changing and need the author.

1. `\section{Tissue ranges from the medical literature buy accuracy and data
   efficiency}` in `3-2_further_contributions.tex`. "Buy" is the thesis's
   recurring figurative verb for a trade. In a heading it reads as marketing.
   Plainer: *Tissue ranges from the medical literature improve accuracy and
   data efficiency*.
2. `\section{The task fixes what is computed and the procedure how far it
   spreads}` in `7-1_discussion.tex`. The second clause drops its verb, so the
   heading has to be read twice. Plainer: *The task fixes what is computed and
   the procedure fixes how far it spreads*.

## Author notes

Three things linguistic editing cannot settle.

1. **`sec:disc_levels` reads as a contradiction on first pass.** It says
   "different components of the training setup settle different structural
   properties, and that the objective settles none of them directly", two
   sentences after saying that `\cref{chap:attention}` "finds that the
   objective settles whether a Transformer's attention weights stay close to
   symmetric". The two are reconcilable through that chapter's own
   limitations, which say the clean statement concerns the set of token pairs
   and that the loss is only part of what fixes it. A reader who has not read
   that limitation will see a contradiction. Left unchanged, because fixing it
   means deciding what the sentence should claim.
2. **"so they sit on different scales"** in `4-1_grokking.tex`, of Lion and the
   credit equalisation. What the two scales are is not said, and the next
   sentence gives a different distinction. Left unchanged, because the
   intended meaning is not recoverable from the text.
3. **The survey's contribution statement** is still the one a reader will
   check hardest, and the register flagged by the reviewer is unchanged. It is
   item 3 in `08_remaining_work.md`.

## Change log

Every changed passage, taken from the diff against `HEAD` rather than
retyped, so the quoted text is exact. A passage is one contiguous run of
changed sentences, which is sometimes more than one sentence where two fixes
fell next to each other.

### `sections/0-1_abstract_en.tex` (14 passages)

**1. Original:** Two networks can learn the same arithmetic equally well and use very different amounts of themselves to do it.

**Revised:** Two networks can learn the same arithmetic equally well and use very different fractions of their units to do it.

**Reason:** A reflexive abstraction chosen for effect. A paper says what fraction of the units is used.

**2. Original:** Alter one property of the update, which parameters share a normalising factor, and the same solution occupies about $254$ units at $0.976$, with the problem itself untouched.

**Revised:** Alter one property of the update, which parameters share a normalising factor, and the same solution occupies about $254$ units at $0.976$, with the task unchanged.

**Reason:** "Untouched" is this thesis's word for the baseline network, so using it for the task collides with that sense, and "problem" varies from "task", which is the word used everywhere else.

**3. Original:** The arithmetic a network is asked to compute therefore leaves how much of the network does the computing open, and the way training divides the error among the neurons settles it.

**Revised:** The task therefore does not fix how much of the network does the computing. That is settled by how training divides the error among the neurons.

**Reason:** "Leaves ... open" is wrapped around a clause, so the predicate finishes eleven words after it starts, and the two halves are then balanced against each other.

**4. Original:** Specialised agents are giving way to agents built on pretrained foundation models, while how those agents learn and what they observe are unsettled, and six limitations recur across the field.

**Revised:** Specialised agents are giving way to agents built on pretrained foundation models. How those agents learn and what they observe are unsettled, and six limitations recur across the field.

**Reason:** A "while" clause joins three unrelated survey findings into one sentence for balance.

**5. Original:** Both call for a measurement taken inside the network itself.

**Revised:** Both need a measurement taken inside the network.

**Reason:** "Call for" and the emphatic "itself" raise the register above the point being made.

**6. Original:** A unit survives training when its credit outweighs the non gradient part of its own update, and that criterion subsumes three mechanisms previously described one at a time: an L2 term that reaches the weights through the gradient, the small constant that keeps an adaptive optimizer's denominator from vanishing, and a trainable gain that decays away. A normalising factor shared by exactly one neuron is the only part of an update able to shift that ratio, which separates the optimizers in general use from the two rules that carry such a factor.

**Revised:** A unit survives training when its credit outweighs the non gradient term in its own update. That criterion unifies three mechanisms previously described one at a time: an L2 term that reaches the weights through the gradient, the small constant that keeps an adaptive optimizer's denominator from vanishing, and a trainable gain that decays away. A normalising factor shared by exactly one neuron is the only part of an update able to shift that ratio. That separates the optimizers in general use from the two rules that carry such a factor.

**Reason:** "Subsumes" is the more elevated of two words for the same relation and the conclusion already says "unifies". "Term in" replaces "part of" because the discussion uses "term", and because the shared wording otherwise trips the duplication check.

**7. Original:** Imposing a credit profile directly, with a random permutation deciding which neuron receives which magnitude, moves it the same way, which excludes an account in which the credit merely tracked what the neurons were already doing.

**Revised:** Imposing a credit profile directly, with a random permutation deciding which neuron receives which magnitude, moves it the same way, which rules out the credit having merely tracked what the neurons were already doing.

**Reason:** "Excludes an account in which" is an abstract construction where a paper says "rules out".

**8. Original:** The choice carries a price at each end of its range.

**Revised:** Both ends of the range have a cost.

**Reason:** A figurative formulation for a plain statement about two costs.

**9. Original:** The advantage is a narrow one.

**Revised:** The advantage is narrow.

**Reason:** The constructed variant of a plain predicate adjective.

**10. Original:** Hold the credit assignment algorithm fixed and vary the training objective, and a Transformer's attention weights accumulate a sum restricted to whichever ordered token pairs that objective admits.

**Revised:** Hold the credit assignment algorithm fixed and vary the training objective, and a Transformer's attention weights accumulate a sum over the ordered token pairs that objective allows.

**Reason:** "Restricted to whichever ... admits" is strained. The sum is over the pairs the objective allows.

**11. Original:** Every measurement of a trained network depends on the readout that produced it, this thesis's own measurement included.

**Revised:** Every measurement of a trained network depends on the readout that produced it, including this thesis's own.

**Reason:** The trailing "X included" tag is a flourish.

**12. Original:** Most of what the probe then reports is that drift.

**Revised:** The probe then reports mostly that drift.

**Reason:** A pseudo-cleft, which fronts the predicate so that a plain statement arrives with the cadence of a verdict.

**13. Original:** A structure that training settles can also be built into an architecture, and one architecture did so before any of this was measured.

**Revised:** A structure that training settles can also be built into an architecture.

**Reason:** An architecture is made to act, which Section 3.6 excludes, and the chronology the clause asserts is stated again in the next sentence.

**14. Original:** The model has so far been demonstrated only on line drawings, so the thesis closes by setting out what a representation of this kind would need in order to serve as the state of an agent's model of its environment.

**Revised:** The model has so far been demonstrated only on line drawings, so the thesis closes by setting out what a representation of this kind would need to serve as the state of an agent's model of its environment.

**Reason:** "In order to" where "to" does the same work.

### `sections/1-1_introduction.tex` (22 passages)

**15. Original:** (nothing, this passage was added)

**Revised:** A trained network is usually read as a record of its task. The features it builds and the way it arranges them are taken to be what the problem required, so a second network trained on the same problem should arrive at much the same solution. That reading supports the comparison of representations across models, the reuse of a trained network on a new problem, and the expectation that what is learned by taking one network apart carries to the next one. A task is only part of what produces a network. The architecture, the initialisation, the objective and the rule that decides how an error is apportioned across the parameters all contribute to the solution training arrives at. Almost all of the evidence for that reading comes from networks that differ in the task and share the rest, with the rule held fixed at backpropagation under an adaptive optimizer. A comparison of that kind leaves the task and the procedure entangled. Holding the task fixed and varying the rule separates them. The property followed here is how much of a layer carries the computation, counted in a setting where the solution is known neuron by neuron.

**Reason:** Not part of this pass. The chapter opened on the measurement itself and the author judged that it does not read as an introduction, so three paragraphs of build up were added earlier on 2026-11-17. Recorded in the file's own header.

**16. Original:** The object measured throughout needs a name.

**Revised:** (removed)

**Reason:** A sentence that announces a definition is coming. The definition follows immediately.

**17. Original:** The word carries two qualifications. It is narrower here than in mechanistic interpretability, where a circuit means a subgraph of components. The measure behind it is borrowed from the neuroscience literature on how far a representation spreads over a population, a borrowing that \cref{sec:bg_sparsedistributed} states along with the three respects in which the analogy fails. Training a network involves a set of choices, and this thesis varies them one at a time, so they are worth separating. First come the target function and the data drawn from it, then the loss written to get the network there, then the architecture and the width.

**Revised:** The word is narrower here than in mechanistic interpretability, where a circuit means a subgraph of components. The measure behind it is borrowed from the neuroscience literature on how far a representation spreads over a population, and \cref{sec:bg_sparsedistributed} gives the three respects in which the analogy fails. Training a network involves a set of choices, and this thesis varies them one at a time. First come the target function and the data drawn from it, then the loss used to train it, then the architecture and the width.

**Reason:** Announces a count before delivering it, which check_prose.py screens for. In the same block, "a borrowing that X states along with" makes a section state a borrowing.

**18. Original:** The pair of the last two is the \emph{learning rule}.

**Revised:** The two together are the \emph{learning rule}.

**Reason:** An unnatural way to refer to two items just listed.

**19. Original:** \Cref{chap:attention} fixes backpropagation and varies the loss, which in a decoder is realised partly by a mask over which positions may attend to which, so the architecture moves with it, which that chapter states.

**Revised:** \Cref{chap:attention} fixes backpropagation and varies the loss. In a decoder the loss is realised partly by a mask over which positions may attend to which, so the architecture moves with it, as that chapter says.

**Reason:** Two relative clauses chained, the last of which only notes that the chapter mentions the point.

**20. Original:** Two entries are held fixed throughout and are not varied by any chapter: the loss, except where \cref{chap:attention} varies it, and the scale at which the weights start. The second is not a neutral omission, since a small initialisation is itself known to leave few neurons in use, and \cref{chap:grokking} checks that the effect it reports survives across a range of initialisation scales.

**Revised:** Two entries are held fixed throughout: the loss, except where \cref{chap:attention} varies it, and the scale at which the weights start. The second matters, because a small initialisation is itself known to leave few neurons in use, and \cref{chap:grokking} checks that the effect it reports survives across a range of initialisation scales.

**Reason:** "Held fixed throughout" and "not varied by any chapter" say the same thing twice, and "is not a neutral omission" states a point by negating an abstraction.

**21. Original:** The quantity the condition is about is therefore set jointly by the backward pass and by whatever the optimizer shares a normaliser over, and an account that gives credit assignment to the backward pass alone cannot state the condition.

**Revised:** The quantity the condition is about is therefore set jointly by the backward pass and by whatever the optimizer shares a normaliser over. An account that gives credit assignment to the backward pass alone cannot state the condition.

**Reason:** Two claims joined by "and" into one long sentence.

**22. Original:** That single case carries more weight than its count suggests.

**Revised:** (removed)

**Reason:** Tells the reader the significance of a case before giving the evidence for it.

**23. Original:** The claim of this thesis therefore holds for a rule the thesis author had no hand in writing.

**Revised:** The claim of this thesis therefore holds for a rule the thesis author did not design.

**Reason:** An idiom from general prose rather than from machine learning writing.

**24. Original:** Three concern how the field measures what it builds and the conditions it builds for, and one, planning over many steps, the survey places partly in the model and partly in an environment whose dynamics are unknown. Two concern what training produced, which is where this thesis starts, and \cref{chap:acu} gives the sort in full.

**Revised:** Three concern evaluation and deployment, and one, planning over many steps, the survey places partly in the model and partly in an environment whose dynamics are unknown. Two concern what training produced, which is where this thesis starts, and \cref{chap:acu} sets all six out in full.

**Reason:** A rhetorically balanced restatement of "evaluation and deployment", which is what the abstract calls them.

**25. Original:** Modular addition earns the detailed work because it is one of the few settings where the answer can be read off a trained network directly. The algorithm is known, so counting how many neurons implement it measures something whose meaning is not in doubt, and the network is small enough that every neuron can be examined.

**Revised:** The detailed work goes into modular addition because it is one of the few settings where the answer can be read off a trained network directly. The algorithm is known, so counting how many neurons implement it measures a quantity with a clear meaning, and the network is small enough that every neuron can be examined.

**Reason:** A task is made to earn something, which Section 3.6 excludes, and "something whose meaning is not in doubt" is a circumlocution for a quantity with a clear meaning.

**26. Original:** The control that closes this imposes a credit profile directly and uses a random permutation, drawn once per run, to decide which neuron receives which magnitude, so the assignment has nothing to do with what any neuron is computing.

**Revised:** The control for this imposes a credit profile directly and uses a random permutation, drawn once per run, to decide which neuron receives which magnitude, so the assignment has nothing to do with what any neuron is computing.

**Reason:** "Closes this" leaves its object implicit.

**27. Original:** The condition itself is general and comes through that change intact.

**Revised:** The condition itself is general and survives that change.

**Reason:** A figurative phrase where the thesis elsewhere says "survives".

**28. Original:** Of the four prices named so far, three follow from what the measure counts. The fourth has a different source.

**Revised:** Three of the four prices named so far follow from what the measure counts. The fourth comes from somewhere else.

**Reason:** Fronting the count announces it before delivering it.

**29. Original:** Bidirectional training enters each pair in both orders and the weights stay close to symmetric, while autoregressive training makes a token the target once and the context of every later token, and the weights become directional, meaning that columns of high norm come to outnumber rows of high norm~\cite{saponati_underlying_2025}. The measured object there is a column of a bilinear form, where \cref{chap:grokking} counts neurons, so a second component is settling a second property and the measurement is a different one.

**Revised:** Bidirectional training enters each pair in both orders and the weights stay close to symmetric. Autoregressive training makes a token the target once and the context of every later token, and the weights become directional, meaning that columns of high norm come to outnumber rows of high norm~\cite{saponati_underlying_2025}. The measured object there is a column of a bilinear form, where \cref{chap:grokking} counts neurons, so the property and the measurement are both different.

**Reason:** A "while" clause joins two separate results for balance. The citation stays on the clause it supported.

**30. Original:** Part of the result is uncomfortable.

**Revised:** (removed)

**Reason:** Tells the reader how to feel about a result before giving it.

**31. Original:** One piece of evidence comes through clean, since an optimizer that normalises per neuron reaches a distributed circuit while holding each neuron's incoming weight norm fixed, which leaves no room for scale moved between a neuron's incoming and outgoing weights to account for its result.

**Revised:** One piece of evidence is unaffected. An optimizer that normalises per neuron reaches a distributed circuit while holding each neuron's incoming weight norm fixed, which leaves no room for scale moved between a neuron's incoming and outgoing weights to account for its result.

**Reason:** "Comes through clean" is an idiom from outside scientific writing, and the sentence packs a claim and its evidence into one.

**32. Original:** It reaches by construction the redundancy of support that a learning rule can be made to produce by training, and it reached it first: that work was submitted in $2024$ and the grokking work is from $2026$, so the two lines converge on a mechanism with neither one following from the other.

**Revised:** It reaches by construction the redundancy of support that a learning rule can be made to produce by training. That work was submitted in $2024$ and the grokking work is from $2026$, so the two lines reached the same mechanism independently.

**Reason:** A colon stages as a reveal what the two dates then state plainly, and the closing clause is a balanced restatement of "independently".

**33. Original:** It required no experiments, since it applies the method of one chapter to the measure of another, and a reader with both chapters open will ask it first.

**Revised:** It required no experiments, since it applies the method of one chapter to the measure of another.

**Reason:** A claim about what a reader will do, which is rhetorical rather than scientific.

**34. Original:** \item Three contributions of the frame itself: the vocabulary above, a sort of the survey's six gaps by what each one is a property of, and the application of one chapter's standard for readouts to another chapter's measure, which is the one place where the method of one chapter is turned on the measure of another.

**Revised:** \item Three contributions of the frame itself: the vocabulary above, a sorting of the survey's six gaps by what each one is a property of, and the application of one chapter's standard for readouts to another chapter's measure, which is the one place where the method of one chapter is turned on the measure of another.

**Reason:** "A sort of" reads as "a kind of". "Sorting" names the act.

**35. Original:** The claim about circuits would go with it, since that chapter is where it is established. Four things would remain: an independent structural result about attention weights in models at scale, a methodological correction to how latent world models are scored, a survey that sets the stake, and an architecture that reaches the same mechanism by another route. They amount to a body of work, while the argument of this thesis rests on a single pillar.

**Revised:** The claim about circuits would go with it, since that chapter carries the evidence for it. Four things would remain: an independent structural result about attention weights in models at scale, a methodological correction to how latent world models are scored, a survey that poses the question, and an architecture that reaches the same mechanism by another route. They amount to a body of work, and the argument of this thesis rests on one chapter.

**Reason:** "Establishes" is on Section 3.7's list of verbs larger than the evidence.

**36. Original:** A citation in the margin is a work at its first mention in a chapter, and the bibliography carries all of them in full.

**Revised:** A margin citation marks a work at its first mention in a chapter, and the bibliography carries all of them in full.

**Reason:** The copula equates a citation with a work, which reads as a compression error.

### `sections/2-1_related_work.tex` (21 passages)

**37. Original:** Fitting alone constrains very little.

**Revised:** (removed)

**Reason:** A short closing declarative that restates the clause before it.

**38. Original:** Many of them reach the same training loss, and they differ in properties the loss never sees: how large the weights are, how wide the margin is, how the computation is arranged across the network's parts.

**Revised:** Many of them reach the same training loss, and they differ in properties the loss does not constrain: how large the weights are, how wide the margin is, how the computation is arranged across the network's parts.

**Reason:** Gives the loss perception. "Does not constrain" says what is meant.

**39. Original:** Each such freedom pins something in the flow. Weight decay and momentum break these conservation laws, and they break them in ways that can be written down.

**Revised:** Weight decay and momentum break these conservation laws in ways that can be written down.

**Reason:** Restates the general statement made two sentences earlier, in figurative terms, and "break these conservation laws, and they break them" repeats the verb to build a balanced second half.

**40. Original:** The closest the literature comes to a structural claim is the bias of deep matrix factorisation towards solutions of low rank, which is a statement about the spectrum~\cite{arora_implicit_2019, gunasekar_characterizing_2018}.

**Revised:** The closest the literature comes to a structural claim is the bias of deep matrix factorisation towards solutions of low rank, a statement about the spectrum~\cite{arora_implicit_2019, gunasekar_characterizing_2018}.

**Reason:** The tacked on ", which is ..." gloss that Section 3.4 lists.

**41. Original:** That is the opening this thesis works in: a property the literature has not asked about, and a component of the procedure it has not varied.

**Revised:** This thesis works on a property the literature has not asked about, and on a component of the procedure it has not varied.

**Reason:** "The opening this thesis works in" is a metaphor, and the colon stages the two items as a reveal.

**42. Original:** A biological circuit has no obvious way to hold that transpose, which is the objection that sent people looking for alternatives~\cite{crick_recent_1989}.

**Revised:** A biological circuit has no obvious way to hold that transpose, and that objection motivated the alternatives~\cite{crick_recent_1989}.

**Reason:** A narrative gloss tacked onto the claim.

**43. Original:** Weight normalisation is a different thing despite the resemblance. It reparameterises those weights into a direction and a length and leaves the update itself alone~\cite{salimans_weight_2016}, so a neuron's gradient is never rescaled against the other terms of its update. \Cref{chap:grokking} measures both, and only Nero distributes. These methods are usually compared on convergence speed and final accuracy, and sorted along axes other than the one above, which is the axis \cref{chap:grokking} sorts them along.

**Revised:** Weight normalisation reparameterises those weights into a direction and a length and leaves the update itself alone~\cite{salimans_weight_2016}, so a neuron's gradient is never rescaled against the other terms of its update. \Cref{chap:grokking} measures both, and only Nero reaches a distributed circuit. These methods are usually compared on convergence speed and final accuracy, and sorted along axes other than the one above. \Cref{chap:grokking} sorts them along this one.

**Reason:** A sentence that exists only to deny a resemblance before the explanation; the explanation itself makes the difference clear.

**44. Original:** A margin analysis of a one hidden layer model sharpens the picture and bundles two properties together.

**Revised:** A margin analysis of a one hidden layer model bundles two properties together.

**Reason:** "Sharpens the picture" is figurative filler that adds nothing to what follows.

**45. Original:** Running through this work is the assumption that the task settles the answer.

**Revised:** The assumption running through this work is that the task settles the answer.

**Reason:** A literary inversion.

**46. Original:** The first position has a clean statement in the proposal that perception is built from the responses of cells of increasing specificity~\cite{barlow_single_1972}, and the second in the argument that a concept is better held as a pattern over many units, each of which participates in many concepts~\cite{hinton_distributed_1986}.

**Revised:** The first position is stated in the proposal that perception is built from the responses of cells of increasing specificity~\cite{barlow_single_1972}, and the second in the argument that a concept is better held as a pattern over many units, each of which participates in many concepts~\cite{hinton_distributed_1986}.

**Reason:** Evaluates the statement. The plain verb says the same.

**47. Original:** Optimising a linear code of natural images for sparse activity yields filters that are localised, oriented and bandpass, which is what receptive fields in primary visual cortex look like~\cite{olshausen_emergence_1996}, and the argument has been developed as a general principle for sensory coding~\cite{olshausen_sparse_2004} and realised in learning rules that produce sparse representations~\cite{foldiak_sparse_1995}. Cells of remarkable specificity do exist: single neurons in the human medial temporal lobe respond to one person across photographs, drawings and the written name~\cite{quianquiroga_invariant_2005}.

**Revised:** Optimising a linear code of natural images for sparse activity yields filters that are localised, oriented and bandpass, like receptive fields in primary visual cortex~\cite{olshausen_emergence_1996}, and the argument has been developed as a general principle for sensory coding~\cite{olshausen_sparse_2004} and realised in learning rules that produce sparse representations~\cite{foldiak_sparse_1995}. Cells of high specificity do exist. Single neurons in the human medial temporal lobe respond to one person across photographs, drawings and the written name~\cite{quianquiroga_invariant_2005}.

**Reason:** A tacked on ", which is what X look like" gloss.

**48. Original:** The relation between that literature and this thesis is an analogy, and where it fails should be said before the measure is borrowed from it.

**Revised:** The relation between that literature and this thesis is an analogy, and it fails in three respects.

**Reason:** Comments on the order of presentation rather than stating the content.

**49. Original:** A representation carried by few cells buys something else.

**Revised:** A representation carried by few cells has a different advantage.

**Reason:** Figurative where the sentence can name what is gained.

**50. Original:** How much a trained network depends on single directions in activation space varies, and depending on few of them goes with worse generalisation~\cite{morcos_importance_2018, zhou_importance_2018}.

**Revised:** Trained networks differ in how much they depend on single directions in activation space, and depending on few of them goes with worse generalisation~\cite{morcos_importance_2018, zhou_importance_2018}.

**Reason:** A subject clause ending in "varies" leaves the sentence hard to parse.

**51. Original:** A measure taken over the units of a layer inherits whatever freedom the parameterisation leaves in the size of a unit's weights, which is why \cref{chap:grokking} reports measures tied to the computation alongside the structural one, and why the two do not always agree.

**Revised:** A measure taken over the units of a layer inherits whatever freedom the parameterisation leaves in the size of a unit's weights. \Cref{chap:grokking} therefore reports measures tied to the computation alongside the structural one, and the two do not always agree.

**Reason:** Two "which is why" clauses hang off one sentence.

**52. Original:** Stated neutrally, the two objectives define different sets of ordered token pairs, and the update to the attention weights is a sum over the pairs the objective admits.

**Revised:** The two objectives therefore define different sets of ordered token pairs, and the update to the attention weights is a sum over the pairs the objective admits.

**Reason:** Comments on the statement rather than stating it.

**53. Original:** The usual approach is to interrogate a trained network.

**Revised:** The usual approach is to examine a trained network.

**Reason:** "Interrogate" personifies the network and is more dramatic than the work described.

**54. Original:** Averaged over all problems no learner beats any other~\cite{wolpert_free_1997}, so every learner carries a bias and the question is which one, with the classical statement of the cost being the trade between bias and variance~\cite{etal_neural_1992, mitchell_need_1980}.

**Revised:** Averaged over all problems no learner beats any other~\cite{wolpert_free_1997}, so every learner carries a bias and the question is which one. The classical statement of the cost is the trade between bias and variance~\cite{etal_neural_1992, mitchell_need_1980}.

**Reason:** A "with X being Y" absolute clause tacks a second claim onto the sentence.

**55. Original:** The control that catches a readout reporting the wrong quantity is a predictor that learns nothing. Several fields have found headline results that a trivial baseline matches once someone ran one~\cite{ferraridacrema_really_2019, musgrave_metric_2020, lin_neural_2019}, and in each case the field answered with a protocol~\cite{henderson_deep_2018}.

**Revised:** A predictor that learns nothing is the control for a readout that reports the wrong quantity. Several fields have found that a trivial baseline matches their headline results once it is run~\cite{ferraridacrema_really_2019, musgrave_metric_2020, lin_neural_2019}, and in each case the field answered with a protocol~\cite{henderson_deep_2018}.

**Reason:** Packs the control's purpose into its subject. Naming the control first is plainer.

**56. Original:** Associative memory made the idea precise, and the precise form of it turned out to be a rigid one.

**Revised:** Associative memory made the idea precise, in a rigid form.

**Reason:** Repeats "precise" and stages the rigidity as a discovery.

**57. Original:** The third is that these models have dynamics by which a representation settles, while none of them defines a transition over the world being represented, so there is nothing in them to plan with.

**Revised:** These models have dynamics by which a representation settles, and none of them defines a transition over the world being represented, so there is nothing in them to plan with.

**Reason:** Two limits are stated plainly and the third is introduced by an ordinal, so the list changes form halfway through.

### `sections/3-1_acu_survey.tex` (12 passages)

**58. Original:** This thesis starts at that distance between what these systems are asked to do and what they manage.

**Revised:** This thesis starts from the difference between what these systems are asked to do and what they manage.

**Reason:** An abstract balanced construction where the paragraph has just given the numbers.

**59. Original:** The survey draws its boundary in five places, each for a reason.

**Revised:** The survey draws its boundary in five places.

**Reason:** Tells the reader that reasons follow rather than giving them.

**60. Original:** Coverage is also restricted to fully disclosed systems, which leaves out some of the recent commercial products, the ones a reader in $2026$ thinks of first.

**Revised:** Coverage is also restricted to fully disclosed systems, which leaves out the best known recent commercial products.

**Reason:** Appeals to what a reader is imagined to think rather than naming the exclusion. This removes the one numeric token lost in the pass.

**61. Original:** The fourth limit concerns an observation and action loop that changes over time, which the scheme would accommodate while the survey applies it only to interaction patterns that stay fixed, a choice of scope the scheme itself does not force.

**Revised:** The fourth limit concerns an observation and action loop that changes over time. The scheme would accommodate it, and the survey applies the scheme only to interaction patterns that stay fixed. That is a choice of scope the scheme itself does not force.

**Reason:** Stacks a relative clause, a "while" contrast and an appositive on one sentence.

**62. Original:** The modality the agents observe through is moving in one direction without having arrived.

**Revised:** The modality the agents observe through is changing.

**Reason:** A figurative formulation for a trend that the numbers then state.

**63. Original:** The movement is in the yearly counts: agents observing through images go from none in $2022$ to $12$ in $2023$ and $19$ in $2024$, while the text counts over the same years are $3$, $10$ and $8$.

**Revised:** In the yearly counts, agents observing through images go from none in $2022$ to $12$ in $2023$ and $19$ in $2024$, while the text counts over the same years are $3$, $10$ and $8$.

**Reason:** Fronts the evidence to announce it before giving it.

**64. Original:** The missing ingredient is structural and causal dependency between the actions in a sequence, which is where the difficulty of a real task lies.

**Revised:** Benchmarks lack structural and causal dependency between the actions in a sequence, and that is where the difficulty of a real task lies.

**Reason:** "The missing ingredient" is a figurative noun phrase with a ", which is where ..." gloss hanging off it.

**65. Original:** Against the six the paper sets six directions, which are as much of its contribution as the gaps are.

**Revised:** Against the six the paper sets six directions.

**Reason:** Ranks the paper's contributions rather than reporting them. The list that follows carries the point.

**66. Original:** The remaining one, planning over many steps, does not sort, for a reason the fourth paragraph of this section sets out.

**Revised:** The remaining one, planning over many steps, does not fit either side, for a reason given below.

**Reason:** "Sort" used intransitively, and a cross reference to the prose's own layout.

**67. Original:** The sentence this thesis leans on is the survey's aside that an agent trained on such representations may develop heuristics specific to the situations it saw, which do not carry beyond the training data. The survey's own diagnosis points at the input format, and a heuristic learned in training is a property of what training produced.

**Revised:** This thesis leans on the survey's aside that an agent trained on such representations may develop heuristics specific to the situations it saw, which do not carry beyond the training data. A heuristic learned in training is a property of what training produced.

**Reason:** Fronting announces the evidence before giving it.

**68. Original:** The component this thesis takes is the narrower one, how much data a network needs before it generalises and how well what it learnt carries to a related task. Planning is the gap that does not sort.

**Revised:** This thesis takes the narrower component, how much data a network needs before it generalises and how well what it learnt carries to a related task. Planning is the gap that does not fit either side.

**Reason:** Fronting announces before stating.

**69. Original:** It never varies the procedure with the task, the data, the architecture and the width held fixed, which is the only comparison in which a difference between two trained networks can be attributed to how they were trained, and no survey could.

**Revised:** It never varies the procedure with the task, the data, the architecture and the width held fixed, which is the only comparison in which a difference between two trained networks can be attributed to how they were trained, and no survey could run that comparison.

**Reason:** Leaves the verb implicit at the end of a long sentence.

### `sections/3-2_further_contributions.tex` (6 passages)

**70. Original:** Quantisation reduces the memory a model needs by a large factor, which is the saving it is sold on. It also costs text quality that the human raters noticed and that the standard automatic metrics missed, where the advertising of the day promised a saving without a cost.

**Revised:** Quantisation reduces the memory a model needs by a large factor. It also costs text quality that the human raters noticed and that the standard automatic metrics missed.

**Reason:** Two commercial and journalistic asides about marketing claims rather than about the experiments.

**71. Original:** A method was accepted on a score that was not sensitive to the property the score was taken to stand for, and the gap only became visible when a different readout, human judgement, was applied to the same models.

**Revised:** A method was accepted on a score that was not sensitive to the property the score was taken to stand for, and that only became visible when a different readout, human judgement, was applied to the same models.

**Reason:** "Gap" is this thesis's term for the survey's six gaps, so using it here for something else invites confusion.

**72. Original:** The failure is consistent across the architectures tested.

**Revised:** (removed)

**Reason:** Restates "every one fails on compositions held out from training".

**73. Original:** The work belongs in this thesis as a case where structure was supplied deliberately from outside the data and the gain was measured against the one comparison that settles it, the identical model without that structure.

**Revised:** The work belongs in this thesis as a case where structure was supplied deliberately from outside the data, with the gain measured against the identical model without that structure.

**Reason:** "The one comparison that settles it" followed by an appositive restates what the comparison is. Naming it directly is enough.

**74. Original:** Keyword matching with BM25 returns the $30$ best candidates, a dense search over a vector store using a fine tuned retriever returns $100$, the two candidate sets are merged, and a cross encoder built on a language model rescores what is left.

**Revised:** Keyword matching with BM25 returns the $30$ best candidates, a dense search over a vector store using a fine tuned retriever returns $100$, the two candidate sets are merged, and a cross encoder built on a language model rescores the shortlist.

**Reason:** Implies a filtering step the description does not include.

**75. Original:** This work sits beside the thesis argument because of the form its solution takes.

**Revised:** This work sits beside the thesis argument.

**Reason:** Announces a reason that the next sentence then gives.

### `sections/4-1_grokking.tex` (12 passages)

**76. Original:** Modular addition is one of the few tasks whose generalising solution has been read out neuron by neuron, so a count of how many neurons implement it is a count of something whose meaning is settled, and a network of a few hundred hidden units is small enough that every one of them can be examined. The chapter is where this thesis establishes its claim, and no later chapter establishes it again.

**Revised:** Modular addition is one of the few tasks whose generalising solution has been read out neuron by neuron, so a count of how many neurons implement it has a clear meaning, and a network of a few hundred hidden units is small enough that every one of them can be examined. This chapter is where the thesis makes its case, and no later chapter makes it again.

**Reason:** An abstract circumlocution for a quantity with a clear meaning.

**77. Original:** \emph{Credit participation} applies the same measure to the credit each neuron receives instead of to its outgoing weight norm, so the two are distinct quantities that agree in some of the comparisons and part company in others.

**Revised:** \emph{Credit participation} applies the same measure to the credit each neuron receives instead of to its outgoing weight norm, so the two are distinct quantities that agree in some of the comparisons and disagree in others.

**Reason:** A colloquial idiom.

**78. Original:** Among the eight that concentrate the spread is modest, from $0.470$ to $0.613$ of the layer. Nero and the credit equalisation this chapter introduces reach the other end, near $0.99$, so the full range belongs to this comparison and reaches past the optimizers in general use.

**Revised:** Among the eight that concentrate, the spread is modest, from $0.470$ to $0.613$ of the layer. Nero and the credit equalisation this chapter introduces reach the other end, near $0.99$, so this comparison covers the full range and reaches past the optimizers in general use.

**Reason:** Without a comma the sentence reads as "the eight that concentrate the spread".

**79. Original:** The control that establishes it, holding each neuron's ratio of credit to that term fixed while equalising the gradients, works fully for the decay and the gain and removes about half of the effect for the numerical floor.

**Revised:** The control for it, holding each neuron's ratio of credit to that term fixed while equalising the gradients, works fully for the decay and the gain and removes about half of the effect for the numerical floor.

**Reason:** "Establishes" is on Section 3.7's list.

**80. Original:** Equalising the credit each neuron receives, while leaving every gradient's direction untouched, lifts a layer of $256$ units from $60$ per cent in use to $99$, about $154$ neurons against about $254$. The same expansion follows when the intervention is switched on after the network has already generalised, so the circuit stays open under the rule and is never fixed once at the transition.

**Revised:** Equalising the credit each neuron receives, while leaving every gradient's direction unchanged, lifts a layer of $256$ units from $60$ per cent in use to $99$, about $154$ neurons against about $254$. The same expansion follows when the intervention is switched on after the network has already generalised, so the circuit stays open under the rule rather than being fixed once at the transition.

**Reason:** The abstract says "unchanged" for the same operation, and "untouched" is this thesis's word for the baseline network.

**81. Original:** The distributed circuit's $1540$ epochs about match the $1410$ needed from scratch, so the gain belongs to concentration and no penalty attaches to the spread circuit.

**Revised:** The distributed circuit's $1540$ epochs about match the $1410$ needed from scratch, so the gain belongs to concentration and the spread circuit pays no penalty.

**Reason:** A legal register.

**82. Original:** The effect grows with width: across widths from $32$ to $2048$ the untouched network's participation falls from $0.937$ to $0.162$, so at width $32$ there are $30$ of $32$ neurons in use before anything changes and the intervention finds a thirty first, while at width $2048$ it uses $332$ and the equalised network $2046$.

**Revised:** The effect grows with width: across widths from $32$ to $2048$ the untouched network's participation falls from $0.937$ to $0.162$, so at width $32$ there are $30$ of $32$ neurons in use before anything changes and the intervention reaches $31$, while at width $2048$ it uses $332$ and the equalised network $2046$.

**Reason:** A playful formulation, and Section 3.3 wants the number in maths mode. The introduction already writes it as $31$.

**83. Original:** The condition itself comes through that change intact.

**Revised:** The condition itself survives that change.

**Reason:** A figurative phrase where the thesis elsewhere says "survives".

**84. Original:** That remaining gap, and the $0.91$ against $0.96$ on modular addition, the paper's limitations say the condition does not explain. The condition reaches beyond the toy setting even where the rest of the result has not been measured there.

**Revised:** The paper's limitations say the condition does not explain that remaining gap, or the $0.91$ against $0.96$ on modular addition. The condition reaches beyond the toy setting, even though the rest of the result has not been measured at that scale.

**Reason:** The object is fronted ahead of subject and verb, which forces a re-read.

**85. Original:** Decoupling the decay instead leaves $0.9\%$ at a lower loss still, which follows from the condition and competes with nothing in it: decoupling stops a non gradient term from dominating, and balancing the credit against it does the same thing another way.

**Revised:** Decoupling the decay instead leaves $0.9\%$ at a lower loss still, which follows from the condition and does not conflict with it. Decoupling stops a non gradient term from dominating, and balancing the credit against it does the same thing another way.

**Reason:** A strained negation, and a colon staging the explanation.

**86. Original:** One measurement in this chapter deserves the scrutiny \cref{chap:bounded} brings to readouts, and gets it in \cref{chap:discussion}.

**Revised:** One measurement in this chapter needs the scrutiny \cref{chap:bounded} brings to readouts, and \cref{chap:discussion} applies it.

**Reason:** "Deserves ... and gets it" is a rhetorical pairing.

**87. Original:** All three move the same way and the structural measure is the most generous of them. The second answer is Nero, which holds each neuron's incoming weight norm fixed and still reaches participation $0.986$ at test accuracy $0.985$, so that result cannot be scale moved between the two sides of a neuron.

**Revised:** All three move the same way and the structural measure reports the highest value. The second answer is Nero, which holds each neuron's incoming weight norm fixed and still reaches participation $0.986$ at test accuracy $0.985$, so that result cannot be explained by scale moved between the two sides of a neuron.

**Reason:** Attributes an attitude to a measure.

### `sections/4-2_attention.tex` (6 passages)

**88. Original:** This chapter answers that for a second component, in a different substrate and at a scale the previous setting cannot reach.

**Revised:** This chapter answers that for a second component, on a different object and at a scale the previous setting cannot reach.

**Reason:** Vaguer than "object", which is the word the chapter itself uses for what is measured.

**89. Original:** The chapter contributes one claim to the thesis argument, and the claim should be stated narrowly.

**Revised:** The chapter contributes one claim to the thesis argument.

**Reason:** Instructs on how to state the claim instead of stating it.

**90. Original:** The variable is the objective, and in a decoder part of that variation is carried by the mask over which positions may attend to which, which belongs to the architecture. The paper's own term for this invites a misreading and needs pinning down.

**Revised:** The variable is the objective, and in a decoder part of that variation is carried by the mask over which positions may attend to which, and that mask belongs to the architecture. The paper's own term for this invites a misreading.

**Reason:** A second "which" clause hangs off the first.

**91. Original:** The prediction is borne out in trained models of both kinds.

**Revised:** Trained models of both kinds agree with the derivation.

**Reason:** Section 3.7 asks for what an equation implies and that the measurement agrees, rather than for a prediction.

**92. Original:** If bidirectional training drives the query key product towards symmetry, then initialising it symmetric should start the network closer to where training is going, and the runs confirm that. Encoder models initialised that way reach the final loss of a randomly initialised model as much as $75\%$ sooner at four layers and $35\%$ sooner at twelve, and the spread across corpora is wide: at twelve layers the three runs give $35\%$, $20\%$ and nothing at all.

**Revised:** If bidirectional training drives the query key product towards symmetry, then initialising it symmetric should start the network closer to the structure training produces, and the runs confirm that. Encoder models initialised that way reach the final loss of a randomly initialised model as much as $75\%$ sooner at four layers and $35\%$ sooner at twelve, and the spread across corpora is wide: at twelve layers the three runs give $35\%$, $20\%$ and no gain.

**Reason:** Figurative.

**93. Original:** Two components of the training setup now have a structure attached to them.

**Revised:** Two components of the training setup now each leave a structure behind.

**Reason:** An unnatural collocation.

### `sections/5-1_bounded.tex` (7 passages)

**94. Original:** A regressor is fitted from latent space to physical state on encoded observations and then turned loose on the latents the model predicts.

**Revised:** A regressor is fitted from latent space to physical state on encoded observations and then applied to the latents the model predicts.

**Reason:** A colloquial idiom. The background section already says "applied to predicted latents".

**95. Original:** Where the training loss leaves the norm of a latent free, most of what the probe reports is the drift in that norm. This is the same shape of problem as the one the previous chapters have to answer about their own measure, and \cref{chap:discussion} turns the standard set here back on the participation ratio. The contribution to the thesis argument is therefore twofold. The chapter takes up a property that training leaves open and that something else then settles, which is the thesis's subject in a third substrate.

**Revised:** Where the training loss leaves the norm of a latent free, the probe reports mostly the drift in that norm. The previous chapters face the same problem about their own measure, and \cref{chap:discussion} turns the standard set here back on the participation ratio. The chapter takes up a property that training leaves open and that something else then settles, which is the thesis's subject on a third object.

**Reason:** A pseudo-cleft, changed the same way as the one in the abstract, and "the same shape of problem as the one X have to answer" is an abstract circumlocution.

**96. Original:** It is the methodological chapter and is introduced as such.

**Revised:** It is the methodological chapter.

**Reason:** Comments on the act of introducing.

**97. Original:** Fit a regressor from latent space to physical state on encoded observations, apply it to predicted latents, and it responds to the size of what it is given as well as to the direction, and the training loss of a decoder free world model need not fix that norm.

**Revised:** Fit a regressor from latent space to physical state on encoded observations, apply it to predicted latents, and it responds to the size of what it is given as well as to the direction. The training loss of a decoder free world model need not fix that norm.

**Reason:** Three clauses chained with "and".

**98. Original:** A worse model that drifts less can therefore rank above a better one, and the chapter shows it happening.

**Revised:** A worse model that drifts less can therefore rank above a better one, and the chapter shows that it does.

**Reason:** An informal construction.

**99. Original:** That is a negative result about the authors' own models, and it is the strongest evidence in the chapter that the checks have teeth. Where the training design already keeps the norm in check, the correction changes nothing and should not be applied blindly. Squared error training penalises a wrong norm within the supervised horizon, and there re-projection raises the error for most module and task combinations, because the norm is then carrying the model's uncertainty about an uncertain future and removing it discards information.

**Revised:** That is a negative result about the authors' own models, and it is the strongest evidence in the chapter that the checks can reject a result. Where the training design already constrains the norm, the correction changes nothing and should not be applied blindly. Squared error training penalises a wrong norm within the supervised horizon, and there re-projection raises the error for most module and task combinations, because the norm is then carrying the model's uncertainty about the future and removing it discards information.

**Reason:** A colloquial idiom.

**100. Original:** The chapter asks that an evaluation establish which quantity its readout responds to before its ranking is read.

**Revised:** The chapter asks that an evaluation show which quantity its readout responds to before its ranking is read.

**Reason:** "Establish" is on Section 3.7's list.

### `sections/6-1_cna.tex` (6 passages)

**101. Original:** The learning rule settles how much of a network carries the computation, the training objective settles the symmetry of a weight matrix, and where the loss compares directions alone the norm of a predicted latent is settled by nothing, until a probe is asked to read it.

**Revised:** The learning rule settles how much of a network carries the computation, the training objective settles the symmetry of a weight matrix, and where the loss compares directions alone nothing settles the norm of a predicted latent, which a probe then reads.

**Reason:** Inverts the subject and gives the probe an interlocutor.

**102. Original:** In the Cooperative Network Architecture a sensory pattern is a set of neurons that hold one another in place, so redundancy of support belongs to the architecture, with no regulariser needing to be coaxed into producing it. The parts themselves are built from designed material, since the elementary feature detectors are specified by hand.

**Revised:** In the Cooperative Network Architecture a sensory pattern is a set of neurons that hold one another in place, so redundancy of support belongs to the architecture, with no regulariser required to produce it. The elementary feature detectors are specified by hand.

**Reason:** Figurative where the plain statement is that no regulariser is needed.

**103. Original:** This chapter and \cref{chap:grokking} converge, and neither follows from the other, which the submission dates in the two publication boxes explain.

**Revised:** This chapter and \cref{chap:grokking} converge, and neither follows from the other. The submission dates in the two publication boxes show why.

**Reason:** A "which" clause hangs off a two clause sentence and makes the dates explain the whole of it.

**104. Original:** This chapter computes no participation ratio and runs no deletion protocol, so the mechanism is what connects it to the earlier chapters, with no measurement shared between them.

**Revised:** This chapter computes no participation ratio and runs no deletion protocol, so the mechanism connects it to the earlier chapters, and no measurement is shared between them.

**Reason:** A pseudo-cleft.

**105. Original:** Because a neuron belongs to the representation only while other neurons hold it there, support is structural, and three consequences follow that the chapter demonstrates.

**Revised:** Because a neuron belongs to the representation only while other neurons hold it there, support is structural. The chapter demonstrates three consequences.

**Reason:** The relative clause is separated from its antecedent, so the sentence reads as ungrammatical.

**106. Original:** A net has dynamics of its own, which is how it settles and how it filters, while no transition over the represented world is defined, so there is nothing in the representation to plan with. These are the three limits that \cref{sec:bg_substratelimits} identifies in the whole lineage this work belongs to, and this work inherits all three.

**Revised:** A net has dynamics of its own, by which it settles and filters. No transition over the represented world is defined, so there is nothing in the representation to plan with. \Cref{sec:bg_substratelimits} identifies the same three limits across the whole lineage this work belongs to.

**Reason:** Chains a "which is how ... and how ..." gloss to a "while" contrast and a consequence.

### `sections/7-1_discussion.tex` (12 passages)

**107. Original:** Which component settled a property has to be established before that property is read as a fact about the task.

**Revised:** Which component settled a property has to be identified before that property is read as a fact about the task.

**Reason:** "Established" is on Section 3.7's list.

**108. Original:** That is the same shape of problem as a latent whose norm drifts while its direction stays accurate.

**Revised:** That is the same problem as a latent whose norm drifts while its direction stays accurate.

**Reason:** An abstract circumlocution; dropping "shape of" says it.

**109. Original:** The check that asks how much the reported quantity carries beyond a measure immune to the free direction is the expensive one.

**Revised:** One check asks how much the reported quantity carries beyond a measure immune to the free direction, and that is the expensive one.

**Reason:** A long subject clause delays the predicate to the end of the sentence.

**110. Original:** The headline reads that the intervention raises every measure of spread, with the structural one giving the largest numbers.

**Revised:** The intervention raises every measure of spread, and the structural one gives the largest numbers.

**Reason:** A journalistic framing device.

**111. Original:** One rule settles the gauge question outright.

**Revised:** One rule settles the rescaling question outright.

**Reason:** "Gauge" is used once, without definition, for the rescaling freedom the paragraph has already named.

**112. Original:** If a structural property is settled by the procedure and has a price, then it is a thing to be chosen.

**Revised:** If a structural property is settled by the procedure and has a price, then it is a design choice.

**Reason:** An abstract placeholder for "a design choice".

**113. Original:** The second is to impose the circuit and then establish that the imposition did what it claims.

**Revised:** The second is to impose the circuit and then show that the imposition did what it claims.

**Reason:** "Establish" is on Section 3.7's list.

**114. Original:** The third is to build the structure into the architecture, which is \cref{chap:cna}.

**Revised:** The third is to build the structure into the architecture, as \cref{chap:cna} does.

**Reason:** The relative clause equates the approach with a chapter number.

**115. Original:** The central result is established in one setting and the price is measured only there.

**Revised:** The central result comes from one setting and the price is measured only there.

**Reason:** "Established" is on Section 3.7's list.

**116. Original:** Its other two terms dominate only where the decay reaches a network's normalisation parameters, and where it does not the untouched network still moves from $0.82$ to $0.91$ under the intervention, which the paper's limitations say the condition does not account for.

**Revised:** Its other two terms dominate only where the decay reaches a network's normalisation parameters, and where it does not the untouched network still moves from $0.82$ to $0.91$ under the intervention. The paper's own limitations concede that the condition does not account for it.

**Reason:** A "which" clause attributes the limitation to the whole preceding sentence. The wording also had to differ from the grokking chapter's, which states the same limitation in full, or the duplication check fires.

**117. Original:** \Cref{chap:attention} establishes its mechanism by derivation and verifies it in matched twelve layer models.

**Revised:** \Cref{chap:attention} derives its mechanism and verifies it in matched twelve layer models.

**Reason:** Says "derives" in three words, and "establishes" is on Section 3.7's list.

**118. Original:** The first remains possible, on models anyone can download, and the time to do it ran out. A standard and an argument about a shared mechanism cross the chapters, which falls short of a shared measurement.

**Revised:** The first remains possible, on models anyone can download, and it was not done. A standard and an argument about a shared mechanism cross the chapters, and neither is a shared measurement.

**Reason:** Narrative and colloquial.

### `sections/7-2_conclusion.tex` (4 passages)

**119. Original:** Of the rules compared, Nero is the only published optimizer on the far side of that line, and the credit equalisation introduced for the comparison is the other. The choice is not free.

**Revised:** Of the rules compared, two sit on the far side of that line: Nero, the only published optimizer there, and the credit equalisation introduced for the comparison. The choice has a cost.

**Reason:** "The only ... and ... the other" sets up a contradiction, since "only" excludes a second item.

**120. Original:** That advantage is narrow: the spread circuit's $1540$ epochs are about what training from scratch costs anyway at $1410$, neither circuit helps on a task that only changes which answer each feature votes for, and on modular multiplication no pretrained network beats training from scratch.

**Revised:** That advantage is narrow. The spread circuit's $1540$ epochs are about what training from scratch costs anyway at $1410$, neither circuit helps on a task that only changes which answer each feature votes for, and on modular multiplication no pretrained network beats training from scratch.

**Reason:** A colon staging three caveats as a reveal.

**121. Original:** The two measures anchored in what the network actually computes put the untouched case lower than the structural one does, and all three rise together under credit equalisation, so the direction of the central result survives the check and the level reported by the structural measure is the largest of the three.

**Revised:** The two measures anchored in what the network computes put the untouched case lower than the structural one does, and all three rise together under credit equalisation, so the direction of the central result survives the check and the level reported by the structural measure is the largest of the three.

**Reason:** "Actually" adds emphasis without content.

**122. Original:** The thesis establishes that how far a computation spreads over a network is a property of how the network was trained, that the property can be chosen, and that the choice was priced here in four ways.

**Revised:** This thesis shows that how far a computation spreads over a network is a property of how the network was trained, that the property can be chosen, and that the choice was priced here in four ways.

**Reason:** "Establishes" is on Section 3.7's list, and Section 3.6 excludes the thesis arguing.


---

# Second naturalness pass, 2026-11-26

Run on the committed result of the first pass, at the author's request, on the
same terms: thesis owned prose only, wording and construction only, nothing
scientific changed.

$29$ sentences changed across $11$ files, net $-54$ words. The first pass
changed $152$ and removed $192$, so this one is about a fifth of its size.
That is the expected shape. A second pass over already revised prose either
finds a small residue or it is restyling approved text, which Section 3.1 of
`CLAUDE.md` forbids, so the gain in sentence count is the wrong thing to
maximise here.

Every file was read in full before anything was changed, and most of what was
read was left alone. The passages deliberately not touched include the verdict
first topic sentences that Section 3.8 asks for, the counted enumerations
where the items follow immediately, and the three "the advantage is narrow"
sentences in the abstract, the introduction and the conclusion, which are the
same honest verdict stated once in each of three documents that are read apart
from one another.

## What this pass found that the first did not

Four things, in order of how many instances each had.

1. **Personified abstractions, four instances.** Section 3.6 allows an agent,
   a model, a rule or an optimizer to act, and excludes a task, a benchmark,
   a measure, the field and the literature. The first pass caught "the loss
   never sees". This one caught "Machine learning has mostly assumed", "The
   literature read the concentrated solutions it found", "Several fields have
   found that a trivial baseline matches their headline results", and "in each
   case the field answered with a protocol". A grep for the pattern across all
   thesis owned files now returns nothing.

2. **Sentences carrying more clauses than one idea, four instances.** The
   longest was $51$ words in the conclusion, chaining four clauses with
   "and ... so ... and". Section 3.2 asks for one idea per sentence at about
   twenty words. These were split rather than trimmed, because each held two
   findings.

3. **Announcements that survived the first sweep, four instances.** "Two
   results matter here", "The fourth comes from somewhere else", "The term
   credit assignment needs a gloss here", "The natural next question is". The
   first pass removed $19$ of these and the pattern is the one most likely to
   be reintroduced by any later edit, so it is worth a grep before each commit.

4. **References that do not resolve, three instances.** These are the ones
   worth the pass on their own, because each is an error rather than a matter
   of style. "So a probe stands in for one" had no antecedent for "one", the
   subject of the sentence before it being a negative. "The question came from
   there" pointed across a sentence boundary at the survey. And "The second
   result is the one the thesis uses" counted from "Two results matter here",
   but the result it then described was the second half of the first result,
   not the second result. Removing the announcement exposed the miscount.

## Verification

Per file, against the commit this pass started from: the sets of `$...$`
tokens, `\cite` keys, `\label`, `\ref` and `\cref` names, numeric tokens and
heading texts are all identical. No number, citation, label or heading moved.

Build: $231$ pages, zero LaTeX errors, zero duplicate labels, zero missing
bibliography keys, zero overfull hboxes, nothing printed on top of anything
else, one `??` which is the known upstream attention label. `check_prose.py`
reports zero hard findings and $21$ soft, unchanged. `check_imports.py`
reports zero errors. `git status --porcelain -- imported_papers/` returns
nothing.

## Still open for the author

Unchanged from the first pass, and none of them is a wording question.

1. **The contradiction in `sec:disc_levels`.** The section says the objective
   settles whether attention weights stay symmetric, and then, two sentences
   later, that "the objective settles none of them directly". Reading the
   paragraph, the second sentence looks as though it wants the word *task*
   rather than *objective*, which would agree with the section heading and
   with the sentence after it. That is a change of claim, not of wording, so
   it was left alone in both passes.

2. **"So they sit on different scales"** in `4-1_grokking.tex`, on Lion and
   the chapter's credit equalisation. What "scales" means here is not
   recoverable from the chapter.

3. **The survey's contribution statement** in `3-1_acu_survey.tex` is in a
   more bureaucratic register than the other four and one reviewer read two of
   its sentences as advocacy. It is a claim about who did what, so it stays the
   author's.

## The changes

**1. `0-1_abstract_en.tex`**

**Original:** A survey cannot explain those two, because it never holds a task fixed and varies how a network is trained, and because a success rate cannot separate

**Revised:** A survey cannot explain those two, because it never holds a task fixed while varying how a network is trained, and because a success rate cannot separate

**Reason:** "never holds ... and varies" momentarily parses as "never holds and never varies". The intended reading is a single comparison the survey does not run.

**2. `1-1_introduction.tex`**

**Original:** work, and it settles it through the way the error is apportioned across the neurons.

**Revised:** work, through the way the error is apportioned across the neurons.

**Reason:** The clause repeats "settles it" to no purpose. Saying it once and keeping the mechanism is shorter and no weaker.

**3. `1-1_introduction.tex`**

**Original:** Machine learning has mostly assumed that the task answers the question. The

**Revised:** The assumption has mostly been that the task answers the question. The

**Reason:** Section 3.6 excludes a field from assuming anything. The assumption is real and is stated without an agent, since the actor does not matter.

**4. `1-1_introduction.tex`**

**Original:** The term credit assignment needs a gloss here, because the thesis is examined where it usually means how an error signal reaches a synapse. The

**Revised:** Credit assignment usually means how an error signal reaches a synapse, and this thesis is examined where that is the standard sense. The

**Reason:** The sentence announced that a gloss was coming instead of giving it. The gloss now arrives first.

**5. `1-1_introduction.tex`**

**Original:** The fourth comes from somewhere else. A concentrated network reaches a new task faster by recruiting the neurons it had left idle, and the idle capacity does the work there.

**Revised:** The fourth does not. A concentrated network reaches a new task faster by recruiting the neurons it had left idle.

**Reason:** "Comes from somewhere else" is an announcement with no content, and the closing clause restates the sentence before it.

**6. `1-1_introduction.tex`**

**Original:** Question $6$ is the one question that two chapters bear on.

**Revised:** Question $6$ is the only one that two chapters bear on.

**Reason:** "The one question that" is an emphasis construction where "the only one" says the same thing.

**7. `1-1_introduction.tex`**

**Original:** A cumulative thesis invites the question of what is left if its lead paper is removed.

**Revised:** A cumulative thesis should say what is left if its lead paper is removed.

**Reason:** "Invites the question" is a rhetorical question in disguise, which Section 3.3 excludes. The obligation is the real point.

**8. `2-1_related_work.tex`**

**Original:** wrong quantity. Several fields have found that a trivial baseline matches their headline results once it is run~\cite{ferraridacrema_really_2019, musgrave_metric_2020, lin_neural_2019}, and in each case the field answered with a protocol~\cite{henderson_deep_2018}.

**Revised:** wrong quantity. A trivial baseline has turned out to match the headline results in several fields once it is run~\cite{ferraridacrema_really_2019, musgrave_metric_2020, lin_neural_2019}, and each time the answer was a protocol~\cite{henderson_deep_2018}.

**Reason:** Section 3.6 excludes a field from finding or answering. The finding and the protocols are real and are stated without an agent.

**9. `2-1_related_work.tex`**

**Original:** in relations, and they stopped short of scaling to the inputs that convolutional networks handle routinely.

**Revised:** in relations. They have not scaled to the inputs that convolutional networks handle routinely.

**Reason:** The clause chains a present tense claim to a past tense one with "and", which reads as a concession tacked on. Two sentences, one tense each.

**10. `3-1_acu_survey.tex`**

**Original:** builds. The remaining one, planning over many steps, does not fit either side, for a reason given below. None of the other four is this thesis's subject.

**Revised:** builds. The remaining one, planning over many steps, does not fit either side. None of the other four is this thesis's subject.

**Reason:** "For a reason given below" is a roadmap pointer, which Section 3.8 excludes. The reason arrives three paragraphs later under its own heading.

**11. `3-1_acu_survey.tex`**

**Original:** the argument rests on it. The question came from there.

**Revised:** the argument rests on it. The question came from the survey.

**Reason:** "From there" has no clear antecedent across a sentence boundary. Naming the survey removes the ambiguity.

**12. `3-2_further_contributions.tex`**

**Original:** previous chapter names. One supplies structure from outside the data and measures what it buys, and one holds its knowledge outside the weights altogether.

**Revised:** previous chapter names. One supplies structure from outside the data and measures the gain, and one holds its knowledge outside the weights altogether.

**Reason:** "What it buys" is an idiom from general prose where "the gain" is the plain noun, and the same verb is under review in the section heading.

**13. `3-2_further_contributions.tex`**

**Original:** Two results matter here. Quantisation reduces the memory a model needs by a large factor.

**Revised:** Quantisation reduces the memory a model needs by a large factor.

**Reason:** An announcement of a count before the count is delivered, which is the most common pattern of the first pass.

**14. `3-2_further_contributions.tex`**

**Original:** The second result is the one the thesis uses.

**Revised:** The quality cost is the one the thesis uses.

**Reason:** With the count gone the ordinal had nothing to refer to, and it already pointed at the second half of the first result rather than at the second result. Naming the result removes an error of reference.

**15. `4-1_grokking.tex`**

**Original:** This chapter is where the thesis makes its case, and no later chapter makes it again.

**Revised:** The thesis makes its case here, and no later chapter makes it again.

**Reason:** "This chapter is where" is a pseudo-cleft, Section 3.4 pattern 2.

**16. `4-2_attention.tex`**

**Original:** found that the rule sets how much of a network carries the computation. The natural next question is whether that is a peculiarity of the one component

**Revised:** found that the rule sets how much of a network carries the computation. The next question is whether that is a peculiarity of the one component

**Reason:** "The natural next question" presents the question as inevitable rather than as chosen.

**17. `4-2_attention.tex`**

**Original:** The chapter contributes one claim to the thesis argument. It shows that a second component of the training setup leaves its own structure in the weights, which makes the previous chapter's finding an instance of a general pattern.

**Revised:** The chapter contributes one claim to the thesis argument. A second component of the training setup leaves its own structure in the weights, and that makes the previous chapter's finding an instance of a general pattern.

**Reason:** "It shows that" wraps the claim in a reporting verb, and ", which makes" is the tacked on gloss of Section 3.4.

**18. `4-2_attention.tex`**

**Original:** Two components of the training setup now each leave a structure behind.

**Revised:** Two components of the training setup each leave a structure behind.

**Reason:** "Now each leave" reads as a stumble. The sentence sits at the end of the chapter, so "now" adds nothing.

**19. `5-1_bounded.tex`**

**Original:** forward in its own latent space, and never reconstructs an observation. There is nothing directly interpretable in that space, so a probe stands in for one.

**Revised:** forward in its own latent space, and never reconstructs an observation. Nothing in that space is directly interpretable, so a probe stands in.

**Reason:** "A probe stands in for one" has no antecedent for "one". The subject was the negative "nothing directly interpretable".

**20. `5-1_bounded.tex`**

**Original:** chapter takes up a property that training leaves open and that something else then settles, which is the thesis's subject on a third object. It also

**Revised:** chapter takes up a property that training leaves open and that something else then settles. That is the thesis's subject, here on a third object. It also

**Reason:** A tacked on ", which is ..." gloss carrying the sentence's main claim.

**21. `6-1_cna.tex`**

**Original:** other. The submission dates in the two publication boxes show why. The manuscript below

**Revised:** other, as the submission dates in the two publication boxes show. The manuscript below

**Reason:** "Show why" promises a reason where the dates show that something is possible, not why it happened.

**22. `6-1_cna.tex`**

**Original:** neurons hold it there, support is structural. The chapter demonstrates three consequences.

**Revised:** neurons hold it there, support is structural. The chapter shows three consequences.

**Reason:** "Demonstrates" is a verb larger than the evidence under Section 3.7 and a word Section 3.2 replaces with "show".

**23. `7-1_discussion.tex`**

**Original:** overstate it. The literature read the concentrated solutions it found as what the task offers, and did so on evidence from networks that were all trained the same way.

**Revised:** overstate it. The concentrated solutions that were found were read as what the task offers, on evidence from networks that were all trained the same way.

**Reason:** Section 3.6 excludes the literature from reading anything, and "and did so on" is an awkward way to attach the evidence.

**24. `7-1_discussion.tex`**

**Original:** One check asks how much the reported quantity carries beyond a measure immune to the free direction, and that is the expensive one. Measures tied to the

**Revised:** The expensive check asks how much the reported quantity carries beyond a measure immune to the free direction. Measures tied to the

**Reason:** The label arrived as a gloss tacked to the end of the sentence. Putting it in the subject says the same thing in seven fewer words.

**25. `7-1_discussion.tex`**

**Original:** is small relative to a non gradient term of its update, survives that change, while the claim that the condition explains what is left fails. Its other two terms dominate only where the decay reaches a network's

**Revised:** is small relative to a non gradient term of its update, survives that change. The claim that the condition explains what is left does not. Its other two terms dominate only where the decay reaches a network's

**Reason:** A thirty word sentence carrying a claim and its negation. The negation is a separate finding and gets its own sentence.

**26. `7-1_discussion.tex`**

**Original:** Finally, no single measurement runs across the chapters.

**Revised:** No single measurement runs across the chapters.

**Reason:** "Finally" as an opener stands in for the position of the paragraph, which already says it is last.

**27. `7-1_discussion.tex`**

**Original:** The question this thesis asks has an older form in neuroscience, where it is asked of populations of cells and not of a trained layer, and where the participation ratio used here comes from.

**Revised:** The question this thesis asks has an older form in neuroscience, asked of populations of cells rather than of a trained layer. The participation ratio used here comes from that literature.

**Reason:** Two "where" clauses chained off one main clause, which is the two deep relative clause of Section 3.4.

**28. `7-1_discussion.tex`**

**Original:** The nearer prospect is the one \cref{chap:cna} opens.

**Revised:** \Cref{chap:cna} opens the nearer prospect.

**Reason:** "The nearer prospect is the one X opens" is a pseudo-cleft around a plain transitive sentence.

**29. `7-2_conclusion.tex`**

**Original:** the answer in part. The two measures anchored in what the network computes put the untouched case lower than the structural one does, and all three rise together under credit equalisation, so the direction of the central result survives the check and the level reported by the structural measure is the largest of the three.

**Revised:** the answer in part. The two measures anchored in what the network computes put the untouched case lower than the structural one does, and all three rise together under credit equalisation. The direction of the central result survives the check, and the level reported by the structural measure is the largest of the three.

**Reason:** A forty eight word sentence chaining four clauses with "and ... so ... and". The check and its verdict are two statements.
