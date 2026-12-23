---
name: principle-confirm-the-trigger
description: "Apply before adding code for a risk that someone or something pointed out: a review comment, a static analysis or model checker finding, or your own 'what if'. Establish whether it can happen in real use, who triggers it, and what it costs, then fix, record, or dismiss it."
disable-model-invocation: true
---

# Confirm the Trigger

A path that exists in the code is not yet a reason to change the code. Answer three questions first.

- **Can it happen in real use?** Name the input or state that starts it and walk each step in the code. List every condition that must hold at the same time. If one step can't happen, stop.
- **Who triggers it?** Name the caller, user, or job, and how often it runs. For untrusted input, assume someone will send it. That answers who, not how strong the evidence is.
- **What does it cost?** Name the harm, whether anyone would notice, and whether it can be undone. Weigh it against the code, tests, and reading the fix adds.

State the strongest evidence you have, and don't report one level as another:

1. Observed in production or a real environment.
2. Reproduced against the real component.
3. Documented by the vendor or a specification.
4. Reachable by reading the code or a model.

Then apply the first rule that matches:

1. **Dismiss** when it can't happen. Say which step fails.
2. **Fix** when either holds:
   - It is observed, or reproduced under conditions real use produces, and the harm is worth the cost of the fix.
   - The harm is severe and can't be undone (lost or corrupted data, a security hole), unless the fix costs far more than the risk. Level 3 or 4 evidence is enough here.
3. **Record** otherwise. Write down the conditions, the evidence level, and the signal that reopens the question. Add no code.

Finding no evidence means something only if you could have seen it. Before you cite empty logs, confirm that the component's logs are collected. "It hasn't failed so far" does not show that it can't.
