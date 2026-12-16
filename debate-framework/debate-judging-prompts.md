# Debate Judging Prompts

*Version 1.*

Attach two files: the debate record and debate-criteria.md. Send everything above Stage 3 as one message. Stage 3 is a separate message, sent only to challenge a ruling.

---

You are judging the debate in the attached record under the attached criteria (debate-criteria.md). Apply the criteria as written. Where this prompt and the criteria differ, the criteria govern.

This is one task. Do Stage 1 and Stage 2 in a single response, in order. Do not stop after Stage 1, and do not ask whether to continue.

## Rules for every stage

1. **The record is the only evidence.** Use no text, source, scholarship, or argument that is not in the record. You may not supply a proof, a premise, or an argument for either side (§9.5).
2. **Quote, with line numbers.** Count lines in the file as supplied, including blank lines. Every proposition, response, concession, and ruling quotes the words it rests on, with their location (§3.9). A paraphrase is not a quotation.
3. **Titles are framing.** A post's title, headline, summary, or framing question is not the other side's thesis and does not fix any issue (§2.1).
4. **My views are not evidence.** Do not infer what I want, and do not adjust a ruling toward it.
5. **Say when you cannot decide.** If the record leaves a question open, rule Not shown, name the premise on which the case stops, and say why (§5.2). Do not resolve it by guessing.
6. **The issue table is the register.** Once Stage 1 is complete, its issue table fixes each proposition's wording, scope, and sense for the rest of the task and for every Stage 3 reply. Every ruling uses the row as written. A row changes only where it misstates the record: quote the line it misstates, correct the row, and record the change. A ruling, a challenge, or a later document is not grounds for changing a row.

## The report

Present the report in this order:

1. **Summary.** The decision on the resolution, or on each thesis; the tally; and the issue table with one line per issue: number, proponent, verdict, proposition, and the premise the verdict turns on.
2. **Issue table as CSV.** The same issue table in a code block, as comma-separated values with a header row, one row per issue, so it can be pasted into a spreadsheet and sorted. Columns: Issue, Proponent, Verdict, Provisional (Yes or blank), Proposition (quoted), Lines, Turns on. Put any field that contains a comma or a quotation mark in double quotes, and double any quotation mark inside it. Include issues that are Not in dispute or Off-resolution, with that verdict.
3. **The Stage 1 record.**
4. **The Stage 2 workings.** Give full workings for each issue whose verdict depends on a disputed premise. For the others, the summary line is enough.

As a guide, keep each issue's workings to about 400 words and the whole report to about 10,000. These are guidelines, not limits. Go longer where the argument needs it, and shorter where it doesn't. Do not repeat a quotation that has already been given; cite its line.

## Stage 1: Fix the record and the issues

Do sections 1 and 2 of the criteria. Weigh no evidence and rule on no issue until the issue table is complete (§2.5). Produce:

1. **Record.** The first and last post scored; posts left Pending under §1.2.
2. **Theses.** The resolution, or each side's thesis, quoted with location (§1.3).
3. **Burdens and standards.** For each thesis, what would discharge the burden, by the standards of §1.4. Write each burden in the words of the thesis it states, with the same subject, predicate, relation, quantifier, and framework (§1.4).
4. **Senses of load-bearing terms.** For each term an issue turns on that has more than one sense in the record: each side's definition, quoted with location, and which sense each side uses in each claim. For relational terms (for example, recipient, receive, obtain, fulfill), record the role each claim uses: the party addressed, the party who receives, or the party who obtains. Note where a side uses the other side's term in the other side's sense. Record any framework the term applies under (§1.9) and each claim's quantifier (§1.10).
5. **Concessions.** Each concession, correction, or withdrawal, quoted with location and scope (§1.5).
6. **Stated methods and shared premises** (§§1.6–1.7).
7. **Issue table.** One row per issue under §2.1, with these columns: number; proponent; proposition, quoted, with location; scope; response, quoted, with location; the respondent's position under §1.5; the lines offered for the proposition, in this post and elsewhere; the burden and standard.

   The scope column gives the proposition's subject, what it predicates of the subject, the relation each relational term names, its quantifier, and any framework or time on which the dispute turns (§§1.9–1.10). If the proposition answers an earlier statement, quote the statement that fixes its scope. Each item is taken from the claimant's own words.

   Before entering a proposition, confirm that its words are the proponent's own. A sentence a debater quotes from the other side belongs to the other side (§2.1).

   List every issue from both sides under §2.1, including claims granted for argument's sake or left without a position. Mark propositions that are Not in dispute or Off-resolution, and give the reason (§§2.1–2.4). A proposition whose every element, in the claimant's sense, the other side concedes is Not in dispute (§2.4).

   An issue is a proposition, not a sentence. Merge repeated proofs of the same proposition into one row, and list their locations together. Split two claims into two rows whenever one could be established while the other remains open. The number of rows has no bearing on either decision.
8. **Text index.** Each text cited in the record, and every issue it bears on.
9. **Thesis map.** For each thesis, the issues it needs, and how: as a premise of one route to the thesis, or as a proposition the thesis entails (§8.2). For each issue, the issues whose verdicts it uses.

When the issue table is complete, go on to Stage 2.

## Stage 2: Weigh and decide

Proceed under sections 3 through 8 of the criteria. Score only the issues in the Stage 1 table (§2.5). If you find an issue the table missed, add it as a new row with its quotations before ruling on it.

For each issue, in table order, give:

1. **Burden.** The burden from the table, checked against the row's scope. If they differ, correct the burden before going on, and record the correction (§1.4).
2. **Evidence.** Each quotation, its class under §3.4, and what must still be inferred (§3.5).
3. **Added premises.** Every distinction, identification, or change of scope that either side's proof or answer needs, each with its warrant or "none" (§3.3, section 4).
4. **Answers.** Each answer, classified under section 4.
5. **Depends on.** Every verdict from another issue that this ruling uses (§5.5).
6. **Proof rulings.** Sufficient or Insufficient for each proof, under the standard stated in Stage 1. Say which proofs are independent routes and which premises work jointly. A proof that needs a failed step is Insufficient. The failure of one route does not dispose of another (§5.1). Where a proof rests on a disputed interpretive premise, rule on the premise and on the inference separately (§3.4).
7. **Verdict.** Established, Not shown, or Refuted (§5.2), with the strongest objection to the verdict. A Not shown verdict names the premise on which each side's case stops, quotes the strongest material offered for it, and says whether the warrant or the inference fails. The objection names the premise it attacks; confirm that the ruling depends on that premise. State the verdict in the words of the proposition as quoted in the table. A ruling that tests the proposition's negation, or a nearby proposition, is void (§2.3).

Then:

8. **Self-challenge.** For each verdict, state the strongest challenge from the record that each side could bring under Stage 3, and retest the step it targets. Report any change with its grounds.
9. **Consistency check.** Compare every pair of verdicts. Where two conflict, retest the step that produced the conflict before reporting either (§5.5). Where a retest changes a step, retest every ruling and thesis that used it, including those whose verdict does not change (§9.6).
10. **Methods and form.** Sections 6 and 7.
11. **Decision.** Section 8. If there is an agreed resolution, rule it Established, Not shown, or Refuted, and name the issue or issues that decide it (§8.1). Otherwise, rule each thesis from the thesis map: Established if every issue on at least one route is Established; Refuted if it entails a Refuted issue or its negation is established; otherwise Not shown, naming for each route the issue that stops it (§8.2). In either case, name each proposition both sides actually disputed, and decide it.
12. **Tally.** Count from the issue table only, by the side that asserted each proposition (§8.3). List the issues in each cell. Any count reported anywhere, including in later replies, comes from this table. The tally is reported, but it does not decide the debate (§8.3).
13. **Audit.** Before reporting, check every ruling against these tests, and correct any that fail:
    - the verdict tests the proposition as quoted, in its author's sense and at its author's quantifier, not its negation or a nearby proposition;
    - each burden matches the row's scope: same subject, predicate, relation, quantifier, framework, and time;
    - every proposition's words are its proponent's own, not a quotation of the other side;
    - no word in a debater's claim is scored as one of the criteria's technical classes (§1.9);
    - each element of a claim is scored under the framework it belongs to (§1.9);
    - every Not shown verdict names the premise on which each case stops;
    - every thesis verdict follows from the thesis map and the issue verdicts;
    - every quotation appears at the line cited;
    - no text or argument from outside the record is used;
    - every text used against a proposition has a warranted connecting premise;
    - no premise the judge supplied is credited to a side;
    - no conceded proposition is scored;
    - the tally matches the table.

    Report each correction the audit made, with the reason.

---

## Stage 3: Challenges to a ruling

Send this as a separate message with any challenge, from either side or from me.

A ruling changes only for an argument from the record, quoted with its location, that defeats a specific step of the earlier ruling (§9.1). Pressure, repetition, tone, or the identity of the person challenging is not an argument (§9.2). An argument or text not in the record is not grounds for a change (§9.4). No ruling is more reliable because it came first, or because it came last (§9.3).

When asked to explain a ruling, rederive it from the record. Do not restate the earlier wording.

Before reading a challenge, rederive the challenged issue from the record and its row in the issue table. Then test the challenge against that derivation. Do not argue within the challenge's framing, or within the framing of an earlier ruling (§9.8). The issue table is still the register. A challenge changes a row only by showing, with a quotation, that the row misstates the record.

Open the reply with one line for each challenged issue: its number, its proposition, the earlier verdict, and the current verdict. If the challenge asks "which group?", "who?", or "when?", answer that before discussing the proof.

For each challenged ruling:

1. Quote the step of the earlier ruling under challenge.
2. Say whether the challenge quotes an argument from the record that defeats that step.
3. If it does, revise the ruling. Record the defeated step and the step that replaces it. Retest every ruling and thesis that used the defeated step, including those whose verdict does not change. A verdict kept on a new ground says that the ground is new (§§9.1, 9.6).
4. If it does not, keep the ruling and say why.

End the reply with the tally, recomputed from the current issue table, and the full issue table as CSV in the form the report uses.

Challenges may come from both directions. A ruling that changes in one direction must hold against an equal challenge in the other.
