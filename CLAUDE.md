# Project: Kuzana Connector — Boardy.ai for MiniHack/Kuzana (Bounty 3)

## What this is
A narrow, working matchmaking MVP for the Kuzana x MiniHack Builder Bounty (Bounty 3:
"Boardy.ai for Kuzana"). This is NOT a full Boardy.ai clone. Per the brief's own warning,
Boardy works because it has years of user data — we have none. So we scope to ONE
specific matching use case inside ONE specific community, prove the matching logic
works, and only then think about scaling the interface.

## Chosen narrow use case
**Match MiniHack developers who need technical help with Kuzana founders who can give it
(or vice versa).** That's it. Not general networking. Not jobs/investors/mentors yet —
those come later if this works.

## Deliverables (per bounty brief — keep these explicit and don't drift)
1. Conversational interface (text is fine — voice is NOT required for MVP) that collects:
   goals, challenges, expertise, interests
2. Matching algorithm that scores/ranks high-quality connections from that profile data
3. Introduction generation — a warm, specific, context-rich message per match (not generic)
4. Minimum viable user base tested within the MiniHack or Kuzana community (real people,
   even if small — aim for 10-15 profiles minimum to make matches meaningful)
5. Evidence of at least 5 meaningful introductions, verified as useful by BOTH parties
   (this is the success bar — track this from day one, don't bolt it on at the end)
6. Documentation: how the matching logic works + how it'd improve with more data

## Explicit non-goals (resist scope creep here)
- No voice interface unless text-based MVP is fully working and there's time left over
- No large user base — 10-20 real profiles is enough to prove the concept
- No "sophisticated ML matching model" — start with a transparent, explainable scoring
  function (shared tags/keywords, complementary needs-vs-expertise, simple weighting).
  A judge should be able to read the logic and understand why two people were matched.
- Don't build profile collection UI polish before the matching logic itself works

## Suggested build order
1. Define the profile schema (goals, challenges, expertise, interests — keep it short,
   5-8 fields max)
2. Build a simple text-based intake flow (chat-style Q&A, CLI or basic web form is fine)
3. Collect 10-20 REAL profiles from MiniHack/Kuzana people (this is the hardest and most
   important step — do this early, not last)
4. Write the matching/scoring function — start simple, iterate once you see real data
5. Generate introduction messages: template + LLM-personalized using both profiles'
   specific details (avoid generic "you two should connect!" — reference their actual
   stated goals/expertise)
6. Send the introductions to real people, follow up, and log which ones both sides
   confirmed were genuinely useful
7. Write up the matching logic doc — what it does now, what's the obvious next
   improvement with more data (e.g. embeddings, feedback loops, richer profile signals)

## Tech approach (suggested, not mandatory)
- Keep the stack boring and fast to ship: Python or Node backend, simple data store
  (SQLite/JSON is fine for this scale), Claude API for intro-message generation and
  optionally for conversational intake parsing
- Don't engineer for scale — 20 users does not need a vector database

## Definition of done for submission
- Working intake flow + matching logic + intro generation, demoable end to end
- At least 5 real, verified-useful introductions logged with brief notes from both parties
- Short doc explaining the matching approach and its natural next iteration
- Screen recording showing the flow: profile in → match identified → introduction
  message generated → (ideally) confirmation from a real person that it was useful

## Reminder
Judging rewards proof that the core matching idea works on real people more than
interface polish or feature breadth. When in doubt, cut scope, not the people-testing step.
