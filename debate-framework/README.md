# Debate Framework

*Version 1.*

This folder holds the method for judging a debate about what texts say and how much they prove. It has three parts: the criteria a judge applies, the prompts that ask an AI model to apply them, and notes from the judging of one debate.

## The files

- [debate-criteria.md](https://github.com/stablecross/computer-assisted-theology/blob/main/debate-framework/debate-criteria.md) holds the rules. The judge fixes the record and the issues, weighs the evidence, rules on each proof and each issue, and decides the debate. The same rules bind both debaters and the judge.
- [debate-judging-prompts.md](https://github.com/stablecross/computer-assisted-theology/blob/main/debate-framework/debate-judging-prompts.md) holds the prompts. One prompt asks a model to judge the debate. A second prompt carries a challenge to a ruling.
- [debate-judging-postmortem-notes.md](https://github.com/stablecross/computer-assisted-theology/blob/main/debate-framework/debate-judging-postmortem-notes.md) records what happened when several models judged a debate on Dispensationalism: why their results differed, and the faults they made.

## How to judge a debate

1. **Prepare the record.** Put the whole exchange in one file, with every thread. The criteria do not allow a summary to be scored. The judge cites lines by number, so a changed file starts a new round of judging.
2. **Send the judging prompt.** Attach the record and debate-criteria.md, and send the prompt in debate-judging-prompts.md, from the beginning up to Stage 3, as one message. The model fixes the record and the issues, then weighs and decides.
3. **Read the report.** It opens with the decision and the issue table, followed by the issue table as CSV, so it can be pasted into a spreadsheet and sorted.
4. **Challenge any ruling you think is wrong.** Send the Stage 3 prompt with the challenge. Either debater may challenge. A ruling changes only for an argument from the record, quoted with its location, that defeats a step of the ruling. The next section says how to prepare one.

## Preparing a challenge

A challenge can be written by hand or with a model's help. Either way, it must give the judge what the criteria need to change a ruling. For each ruling you challenge:

1. **Name the row.** Give the issue number, and quote the proposition from the issue table.
2. **Quote the step.** Quote the words of the ruling that you say are wrong.
3. **Quote the record.** Give the lines that defeat that step, with their numbers. An argument that is not in the record is not grounds for a change.
4. **Name the fault.** Say what the step got wrong. Section 3 of the postmortem notes lists the faults judges made most often: scoring a term in the other side's sense, widening a claim's domain or quantifier, dropping a predicate, mixing frameworks, recording a grant for argument's sake as a concession, and supplying a premise that neither side argued.
5. **List the sister rows.** A model corrects only the ruling it is shown. If the same fault appears in other rows, challenge each of them in the same message.

Before you write, derive the issue again from the record. Do not argue inside the judge's framing.

A model that helps you prepare a challenge is judging too, and it makes the same kinds of errors. Section 4 of the postmortem notes lists the errors one assisting model made. Check every quotation and line number it gives you against the record before you send the challenge.

## What to expect

Different models reach different results on the same record. The postmortem notes explain why.

A ruling can change from one round to the next, because a model does not remember its earlier reasoning. It rebuilds that reasoning from what was written. Challenge until the rulings stop changing. A fixed point may be reached, but nothing guarantees one.

Judging is expensive. One day of challenge rounds on a large model cost $70.

## The record of a judgment

The criteria require each judgment to record the documents scored and the cutoff, the version of the criteria, the judge, every ruling that rests on a principle the debaters did not agree to, and the history of revisions. Record the model, its version, and the date yourself. A model's report about itself is unreliable.
