# The strategic engineering capability catalogue

*What should we become able to do next?*

Suppose a company wants to reduce its dependence on an expensive external service. Its engineers are reasonably confident that they could build an alternative. What stops them is the difficulty of establishing whether the replacement would behave correctly, moving existing customers to it and recovering if the transition went wrong.

Giving the team a better coding agent might help. It would not necessarily make the replacement feasible.

The company needs several abilities it does not currently possess, or possesses only under unusually favorable circumstances.

Thinking about engineering investment in these terms is useful. It directs attention away from the tools we acquire and towards the work we become capable of undertaking.

## What is a capability?

Having a deployment platform is different from being able to deploy a change without involving another team.

Having thousands of automated tests is different from being able to determine whether a substantially different implementation preserves the behavior customers depend on.

Having extensive documentation is different from being able to investigate an unfamiliar failure without finding the person who originally built the software.

A capability describes something an organization can reliably accomplish under stated conditions. It may depend on tools, knowledge, architecture, people, access and delegated authority.

The distinction matters because a team can own every apparently necessary tool and still lack the ability it wants.

This catalogue describes capabilities that can be particularly valuable when engineering organizations want to change the economics of their work. It is not a maturity model. Some teams will have little need for several of them.

## Understanding and evidence

### 1. Establish domain meaning

**The ability:** Determine what an important business concept means, which situations it applies to and which obligations follow from it.

Consider a subscription that has been canceled. Does access end immediately, at the end of the paid period or after outstanding transactions are settled? The answer may differ legitimately between products.

This capability requires accessible policy decisions, representative customer situations and people who can settle genuine ambiguities. A glossary alone will rarely suffice.

You have a useful degree of this capability when an engineer unfamiliar with a particular rule can recover its meaning, identify its source and recognize a case the rule does not cover.

**What it opens up:** Independent product decisions, more reliable delegation, simpler domain models and less repeated interpretation of requirements.

**What to watch:** Recorded business rules can become obsolete. Their source and applicability matter as much as their discoverability.

Related pattern: [Reusable domain scenarios](https://github.com/grove/patterns-of-compounding-engineering/blob/main/patterns/reusable-domain-scenarios.md).

### 2. Reconstruct required behavior

**The ability:** Discover what an existing system does, why particular behavior matters and which parts must survive a change.

This is particularly valuable in systems that have accumulated years of adaptations without retaining the reasoning behind them.

It requires ways to observe existing behavior, recreate relevant states and find consumers that depend on it. Understanding the surrounding business determines which observations represent obligations and which are accidental.

An engineer should be able to explain why a replacement must preserve a particular behavior, rather than merely demonstrate that the old implementation exhibited it.

**What it opens up:** Legacy modernization, component replacement, dependency removal and the retirement of obsolete behavior.

**What to watch:** Treating the existing implementation as the specification preserves defects and unnecessary complexity as readily as legitimate requirements.

Related pattern: [Differential verification](https://github.com/grove/patterns-of-compounding-engineering/blob/main/patterns/differential-verification.md).

### 3. Verify behavior independently

**The ability:** Establish whether a proposed change meets relevant expectations without relying on the implementation's own account of its correctness.

The expectations need a credible source. The team needs ways to construct meaningful situations and observe relevant consequences.

For a payment system, this might include establishing that repeated delivery of an event cannot create an additional payment. For scheduling software, it might include ensuring that two accepted reservations cannot require the same unavailable resource.

The most useful checks survive changes in implementation strategy.

**What it opens up:** Autonomous delivery, competing implementations, economical replacement and greater freedom to simplify software.

**What to watch:** Independent test machinery is not necessarily independent evidence. Two separately generated artifacts can inherit the same incorrect assumption.

Related patterns: [Executable invariants](https://github.com/grove/patterns-of-compounding-engineering/blob/main/patterns/executable-invariants.md) and [Scenario builders](https://github.com/grove/patterns-of-compounding-engineering/blob/main/patterns/scenario-builders.md).

### 4. Diagnose unfamiliar behavior

**The ability:** Move from an unexpected observation to a supported explanation without depending entirely on the original authors of the software.

This requires meaningful operational information, ways to reproduce relevant conditions and people who understand the limits of the available evidence.

The difference between receiving an alert and being able to explain a failure can be substantial. A dashboard may show that something is wrong without helping anyone determine why.

**What it opens up:** Less dependence on individual experts, safer autonomous operation, better incident recovery and more economical investigation of existing systems.

**What to watch:** A convincing causal explanation is not necessarily the right one. Diagnostic machinery must help distinguish competing explanations.

Related patterns: [Persistent reproducer](https://github.com/grove/patterns-of-compounding-engineering/blob/main/patterns/persistent-reproducer.md) and [Incident to instrument](https://github.com/grove/patterns-of-compounding-engineering/blob/main/patterns/incident-to-instrument.md).

## Changing software

### 5. Investigate and develop independently

**The ability:** Establish the conditions needed to investigate a question or prepare a change without waiting for unrelated work to finish.

This might involve isolated environments, realistic test data, simulated dependencies or a small component that can be exercised separately.

The particular machinery is less important than the independence it provides.

If ten agents can work concurrently but all need the same shared staging environment to determine whether their work is correct, the organization has not acquired much parallel verification capacity.

**What it opens up:** Parallel investigation, faster feedback, competing designs and less coordination.

**What to watch:** An isolated environment may exclude precisely the interactions that make a change difficult. Establish which conclusions it supports.

Related essay: [Architecture for parallel work](https://grove.github.io/engineering-that-compounds/essays/architecture-for-parallel-work.html).

### 6. Change one part without disturbing others

**The ability:** Modify a bounded part of a system without requiring unrelated teams, components or users to coordinate their own changes.

This depends on boundaries that reflect meaningful responsibilities, stable agreements between components and verification of interactions.

A collection of independently deployed services does not establish this capability if changing a business rule still requires simultaneous updates across five of them.

**What it opens up:** Independent delivery, smaller decision scopes, parallel development and more economical architectural evolution.

**What to watch:** Independence has limits. Changes that affect a shared business obligation may genuinely require coordinated decisions.

### 7. Replace an implementation economically

**The ability:** Introduce a substantially different implementation while preserving necessary behavior, state and commitments.

The organization needs to understand what must survive, compare the alternatives, transfer relevant state and manage the transition.

A replacement might involve considerably less new code than the existing component. Its feasibility can nevertheless depend primarily on migrating data and protecting the people who rely on it.

**What it opens up:** Reduced supplier dependence, architectural renewal, simpler software and the freedom to avoid speculative extensibility.

**What to watch:** Replaceability is worth maintaining only where the freedom it provides justifies its cost. A stable, inexpensive component need not be continually replaced.

Related essay: [The economics of replaceability](https://grove.github.io/software-that-improves-with-age/essays/the-economics-of-replaceability.html).

### 8. Withdraw or recover from a change

**The ability:** Limit the consequences of an unsuccessful change and restore an acceptable service.

This may require staged deployment, compatible data representations, operational visibility, recovery procedures and an understanding of effects that cannot simply be reversed.

Turning off a feature is insufficient if customers have already acted on the information it provided.

**What it opens up:** Smaller commitments, safer independent delivery, shorter-lived software and more economical exploration of alternatives.

**What to watch:** Reversing code does not reverse every consequence of executing it. The difficult part may be restoring a customer's position or repairing inconsistent state.

Related essay: [Designing for decisions we haven't made yet](https://grove.github.io/engineering-that-compounds/essays/designing-for-decisions-we-havent-made-yet.html).

## Changing how work is organized

### 9. Delegate a recurring class of work

**The ability:** Let an established kind of work proceed without repeated human direction while maintaining acceptable outcomes.

The prerequisites include discoverable intent, adequate verification, bounded authority and a means of recognizing when the circumstances no longer fit.

A team might achieve this for routine dependency maintenance while retaining close human involvement in changes to authorization or persistent data.

The useful boundary is a class of work, not a declaration that agents are generally trusted.

**What it opens up:** Less routine interruption, more independent execution and recovered attention for difficult decisions.

**What to watch:** Fewer reported exceptions may conceal failures the system no longer recognizes. Monitor outcomes as well as intervention rates.

Related pattern: [Earned delegation](https://github.com/grove/patterns-of-compounding-engineering/blob/main/patterns/earned-delegation.md).

### 10. Eliminate unnecessary work

**The ability:** Discover when a recurring activity is no longer needed and remove the arrangement that creates it.

This requires understanding what the work accomplishes, which people depend on it and whether its purpose can be fulfilled differently.

Automating a reconciliation procedure may be useful. Establishing why two systems repeatedly disagree and removing the source of disagreement may be much more valuable.

**What it opens up:** Permanent reductions in operational burden, simpler software, fewer exceptions and less demand for coordination.

**What to watch:** Work can disappear from an engineering team's view because it has moved to customers, support staff or another department. Follow the consequences beyond the repository.

Related pattern: [Subtraction investigation](https://github.com/grove/patterns-of-compounding-engineering/blob/main/patterns/subtraction-investigation.md).

### 11. Develop new capabilities from existing ones

**The ability:** Recognize how things the organization can already do might make a different kind of work feasible.

Suppose the team can construct representative customer situations, compare business outcomes across two implementations and restore a previous service safely. Together, these abilities may make an unfamiliar migration economical.

It still needs to understand the new migration and the limits of the inherited capabilities. Nothing guarantees that the combination will be sufficient.

This is the capability most directly connected to compounding. The organization becomes better at developing abilities, not merely using the ones it already has.

**What it opens up:** Previously impractical product opportunities, architectural changes and different ways of organizing engineering.

**What to watch:** The cost of understanding, adapting and maintaining inherited machinery may outweigh its contribution. Combining capabilities should be easier than reconstructing them for a reason that can be explained.

Related pattern: [Capability composition](https://github.com/grove/patterns-of-compounding-engineering/blob/main/patterns/capability-composition.md).

## Choose capabilities by starting at the other end

It is tempting to read this catalogue and conclude that the team should acquire all eleven capabilities.

A better starting point is something valuable that the organization currently struggles to do.

- **Replace an expensive legacy service:** Behavioral reconstruction, independent verification, economical replacement and recovery.
- **Let routine changes proceed autonomously:** Domain meaning, independent verification and bounded delegation.
- **Remove cross-team release dependencies:** Independent development, bounded change and recovery.
- **Eliminate recurring maintenance:** Diagnosis, domain understanding and elimination of unnecessary work.
- **Explore more product alternatives:** Domain understanding, independent investigation and verification.
- **Introduce short-lived customer services:** Independent delivery, recovery and safe withdrawal.

These are candidate connections. The actual constraint may be somewhere else.

A team unable to replace its legacy service because of a binding commercial agreement will not solve that problem by acquiring another verification tool.

Start with the desired outcome, establish what prevents it, and find the smallest missing ability that would make a meaningful difference.

## Describe what the investment should make possible

Rather than proposing a quarter-long investment in a new testing platform, the team might state its ambition this way:

*An engineer unfamiliar with our invoicing implementation should be able to compare a replacement calculation against reviewed examples of our current customer agreements and identify discrepancies without involving the original authors.*

That statement gives the investment a purpose and a boundary.

It also helps when deciding how much machinery to build. Perhaps the team needs a small collection of reviewed cases and a straightforward comparison command. Perhaps it needs substantial infrastructure. The capability determines the investment, rather than the other way around.

Record who should be able to use it, under which conditions, and what evidence would establish that they can. Name the work it could subsequently make possible.

Then include what it costs to keep the ability available. A capability dependent on constantly repairing fixtures or tracking changes to an external service is not free once it has been acquired.

## Look for the next possibility

An organization that develops the ability to compare alternative billing implementations has achieved something useful.

If that same ability subsequently helps it understand an unfamiliar accounting requirement, replace another component or introduce a new commercial arrangement, the original investment may have achieved something more significant.

The organization may now be able to undertake valuable work that previously would not have justified its cost.

That is the reason to think about capabilities strategically. They determine not only how the organization performs the work it has chosen, but which work it can reasonably choose in the first place.

The next engineering investment should be informed by both.
