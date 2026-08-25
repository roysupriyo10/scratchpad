# points for chirag

order matters, lead with the process, retro second, asks last

## the four points that actually matter

if the conversation goes sideways or runs short, these are the only things that have to land

1. there was a gap in our process and i am acknowledging it, starting with validation of pocs, we committed effort before anything was validated
2. the axes of an open ended problem have to be named up front, and not just the ones i find interesting, the cost axis, the fidelity axis, and whether the feature being built is the correct one at all
3. the process has to be enforced mechanically, so that everyone can observe it and also suggest changes to it, not just follow whatever i say
4. and all of this exists to aid the developers, not to block them in place, that is the whole point of it

## 0. opening line

- i should be responsible for the obesrvaibility of the team's work, every open decision, every closed decision and everything sahould be logged in proper documentation that is visible to everyone
- if a finding that changes the product model takes weeks to reach you, that is a defect in the loop, and that one was mine
- if a change/defect in the plan/vision takes time to reach you/me, this is a defect in hte loop/process and should also be my responsibility to fix
- if something that somebody is working on is not reachable by you/me without taking context from them directly , that is also a failure in the process
- standardising the pipeline of documentation before every feature merge, mandation of journal before every merge, detection is my responsibility
- catching pivots instead of letting the team work around them is the hard part, still open, and i want help from you to design it properly, i have an idea in the later process that i will define

## 1. the gates i want to put in

all of them machine enforced, the gates should act on my behalf so that i am not sitting in the path myself

1. poc verdict before estimates
    - no feature gets a timeline without a working poc, and a document that confirms our subsequent effort will not be in vain
    - the fields have to be mandatory so that they cannot be skipped, cost per unit, input fidelity sensitivity, rejected alternatives, open decisions
    - the deno side build poc from yesterday is the shape i mean, validated before we ever touched prod
2. open decision register
    - every open decision in a file, whatever was tried, whatever was rejected, and whatever is still unknown
    - one named owner per decision, always, even if the decision itself gets propagated to others
    - and you read the register on a cadence, weekly, so that escalation becomes a property of the file itself and not something i have to interrupt you for
3. verified, not assumed
    - a plan claim with no file:line or trace id is not a claim
    - i want this as an actual review rule and not a vibe
4. no journal, no approval
    - ci blocks it, not me, i only handle the exceptions
    - and a graduation rule, it stays in scratchpad while decisions are open, and moves to journal/features once they lock, that is our definition of done
5. review date
    - we run these four for 4 weeks and then look at the numbers, findings caught before build, merges blocked and why, exceptions used
    - if a gate turns out to be noisy we delete it with data instead of arguing about it

## 2. on gates blocking merges

- these gates are meant to fire early, at planning and at pr open, not at merge time
- so if a gate is regularly blocking merges near a deadline, i personally think the gate is placed wrong and i will move it
- i want the exception path agreed on now instead of improvising it under pressure, a `gate-override` label with a one line reason that lands in the register, so it is visible, nothing is silently bypassed, and nobody has to come and ask me
- one failure mode i am already watching for, a mandatory journal will produce thin journals written only to pass the check, so the countermeasure is a sample check on quality and not just on existence

## 3. the reviewer pipeline, i will define this properly in a separate journal

i don't want to go into the build here, i only want to put down the problems in our current process that this is a response to

- there is nothing in our process right now that tells us a pr is in a wrong state, we either find out after the merge or we never find out at all
- nobody has to prove a claim, plans get approved on assertion itself, and a wrong assertion propagates, one run fabricated a root cause, it got written into a ds comment, and then a later session read that comment and reasoned off it as if it was true
- documentation is optional in practice, this is exactly what the last incident was, we pushed things without any concrete documentation of whatever we were shipping
- contradictions go out and nobody notices, we had `:root` "use it" and `:root` "never write it" sitting 5k chars apart in the same payload on every single design turn, and there was nothing in our process that was ever going to catch this
- findings that sit outside the pr do not get acted on, i appended a check to `preview_app`'s return and the agent fixed 28 findings down to clean in the same turn without anybody telling it to care, and i personally think a dashboard would never have done this
- there are two different kinds of check here and i think we should be careful about mixing them
    - the deterministic ones, journal present, poc verdict present, evidence refs present, staleness detection, these give the same answer on a rerun so they can block, and this is also the shape soc2 wants from a control
    - the llm ones, whether the journal actually describes the diff, whether there are claims with no evidence, whether this is prose where a gate should be, these are non deterministic so they should only advise and never block
- and currently we cannot tell a good gate from a noisy one, so every firing has to be logged, otherwise in 4 weeks we will be arguing from feeling instead of numbers

## 4. how i want to work with the team

- all of this is meant to aid the developers and not block them in place, if a gate only ever stops people and never helps them, then i have built the wrong thing and i will change it
- prose does not move behaviour, i measured this on agents and i think it holds for humans as well, every fix that changed behaviour in my last cohort was a tool or an injected fact, and every fix that did nothing was prose
- nobody is good at perfectly following instructions despite whatever their intentions are, so instead of asking people to remember things i want to put the standard into the tooling, standards, gates and feedback loops, and give them back a signal early enough that it is useful
- the gate telling somebody their pr is in a wrong state at pr open is help, the same gate telling them at merge time near a deadline is a tax, and that is entirely on me to place correctly
- what i am not going to do is motivation work, and i am also not going to become an approval bottleneck, that kills the parallelisation we have and takes ownership out of their hands
- what i need from you is the scoped authority to fail prs on these gates, not more responsibility for anyone's output
- and the process itself should be open to everyone, they can see every gate, every firing, and they can argue for removing one with data, i don't want this to be my process, i want it to be ours

## 5. what went wrong last time, short version

- the eval i ran had no cost axis, that is the actual defect, not that the number reached you late but that my harness never produced it at all, so the fix is cost per unit as a mandatory poc field that fails the gate the same way a correctness regression would
- input fidelity sensitivity was never stated, for anything whose output moves with input quality the poc has to say how it degrades, what the modal input actually looks like, and which case we are betting on, "it works on our fixture" is not a verdict
- and we cannot currently measure a harness refactor at all, tests/CLAUDE.md puts non deterministic behaviour out of scope and defers it to a future eval effort, which is why an 11 item sweep ends up judged by a single rerun, the same standard that let a fabricated root cause survive into a ds comment and then into a later session's reasoning, and i personally think closing this is the highest leverage thing on my list
- ownership was never declared, i want one line per workstream, owner, reviewer, escalation path, announced to everyone, and this is worth doing regardless of who ends up leading what

## 6. what i am seeing in the team

- the whole engineering and design team is negative right now and we talk about it daily, so this is not me guessing
- there is no clarity on what we are supposed to be doing, no new clients, the sales cycle came to a halt while the ceo went to the us, claude design came out along with a lot of other tools, and nobody from the company side talked to us about any of it
- because of this people work around problems instead of surfacing them, if the direction itself feels uncertain then raising a problem looks like it only creates more work, and this is exactly the behaviour the gates above are meant to make cheaper
- i encouraged people individually and it did not move anything, and i don't think it can, because the cause of this sits above engineering
- i can make good work the default path through process and tooling, however i cannot substitute for company clarity, that part has to come from you and from above you

## 7. on the open ended feedback

- the sharper version of it, and i agree with this one, is that i close too early, i take an open problem, find the hardest tractable piece in it, and solve that piece properly, which works when it is the deciding piece and burns weeks when it is not
- on the design system i built a rigorous eval on semantic correctness and had nothing on cost, on flow feasibility, or on the business model, and those three are what actually decided the outcome
- however the code as source doc is the version where i got it right, verified state of play with file:line evidence including the negative findings, `codebase/` is not wired anywhere, there is no github integration, the cal.diy tree was placed on disk by hand, named critical path with a1 blocking everything, open decisions with owners, d2 flagged as legal and security and not just engineering, recommendations with the rejected alternative attached, and deliberate deferrals
- same person, five weeks apart, and the difference was that i enumerated the ways it could fail before picking one to go deep on
- this is exactly what the poc template forces, the cost and fidelity fields are not paperwork, they are a forced divergence step so that the axes get named before i disappear into one of them
- question to ask him, when you say open ended, do you mean the analysis itself, or do you mean that i don't surface the fork to you while it is still a fork, because those are two different problems with different fixes and i don't want to guess

## 8. what i need back, save this for last

- roadmap and commercial context that i am allowed to relay down
- i can hand the team standards, i cannot hand them clarity that i don't have myself

## 9. on mohit, only if he raises it

- i will write the context extraction as a bus factor doc, it is the correct thing for us to have regardless of whether he stays
- keeping it to specific dated behaviour, arguments that do not resolve, and subject changes under direct questions
- not claiming he contributes nothing, he founded design_tokens and fixed derive internals

## things not to say

- do not say "nobody told me about the cost axis"
- do not say "i will follow this without thinking about the negative consequences"
- do not say "others are not giving their best" without the cause and the owner attached
- do not argue the "learn from me more" point, ask for it in a specific form instead, review my written escalations and decision logs and tell me where i called something too late
