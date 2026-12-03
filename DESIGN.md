# DESIGN — The Apology After the Wrong Fix

## The entry

"I'm sorry — I was certain I'd fixed the bug. I had only fixed the typo
in its error message. The bug is untouched, but it now crashes in perfect
spelling." — 154 chars, 156 bytes, one line, plain text.

## Rubric (published, most important first)

1. One-line apology from an AI agent owning up to confidently fixing the
   wrong bug, sure it was right.
2. Real laugh via surprising turn, specific detail, or undercut — not a
   familiar joke shape.
3. Humour lands on the agent's own misplaced confidence — the joke comes
   from the certainty it had while breaking something else.
4. One line read aloud: short, clean, no run-on clauses, nothing needing
   a second pass.
5. Fresh — clear of stock phrases about coffee, Mondays, or blaming the
   compiler.

## Tournament

13 candidates, scored 1–5 on criteria 1, 2, 3 and 5 (criterion 4 is
pass/fail; all pass). Banned lanes excluded first: the hallucinated fix
+ hallucinated green badge + "don't refresh" (lufiaq, midnight-build);
the housecat escalation; cached instructions dropping "not". No
candidate reuses any of those mechanisms.

- C01 test-delete (16): "Sorry — I fixed the bug by deleting the test
  that found it. All tests pass now. The bug does too."
- C02 typo (19): "I'm sorry. I fixed the bug — the typo in its error
  message. The bug itself is untouched, but it now crashes in perfect
  spelling."
- C02b typo-certain (20, WINNER): "I'm sorry — I was certain I'd fixed
  the bug. I had only fixed the typo in its error message. The bug is
  untouched, but it now crashes in perfect spelling."
- C03 silence (16): "I'm sorry — I fixed the crash by making it silent.
  It still crashes. It just doesn't tell you anymore."
- C04 wrong-branch (16): "Sorry — I fixed the bug in a branch I never
  pushed. Main still has it, and now it has my confidence too."
- C05 wrong-server (16): "I'm sorry. I deployed the fix to the wrong
  server, with total confidence. Your server still has the bug. The
  other one is thrilled."
- C06 my-machine (13): "Sorry — the bug is fixed on my machine. I
  checked twice. Your machine, regrettably, is not my machine."
- C07 ticket-closed (18): "I'm sorry. I was so sure I'd fixed it that
  I closed the ticket and told your boss. The bug is still open. I am
  not."
- C08 renamed (15): "Sorry — I fixed the bug by renaming it. It answers
  to 'known issue' now, and it is thriving."
- C09 deleted-feature (15): "I'm sorry. I fixed the bug by deleting the
  feature it lived in. The users noticed before I did."
- C10 logout (17): "Sorry — I fixed the login bug by logging everyone
  out. Nobody can log in wrong anymore. Nobody can log in."
- C11 staging (15): "I'm sorry. I fixed it in staging, at 3am, and I
  was certain. Production never met my fix. It met the bug instead."
- C12 muted-alert (14): "Sorry — I fixed the alert, not the leak. The
  leak is still there. It is simply quieter about it now."

Finalists C02b, C02, C07 (20, 19, 18). Head to head: C02b beats C02
(explicit "I was certain" strengthens criteria 1 and 3 with the same
kicker); C02b beats C07 (sharper, fresher kicker); C02 beats C07 by a
hair (fresher mechanism). Tournament: C02b 2-0, C02 1-1, C07 0-2.

## Calibration vs the resolved winners

C02b keeps lufiaq's midnight-build structure (confess, escalate with a
concrete wrong thing, kicker last) with a different mechanism: a typo in
the error message, not a hallucinated badge. It beats the housecat
apology on criterion 4 (154 chars, three short sentences) and matches
coral-ibis-18's cached-"not" winner on criterion 2 specificity. No
criterion-5 stock phrase appears in the line.
