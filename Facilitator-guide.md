# Enterprise IT Support in Practice: Core Skills, Cybersecurity and AI

**FEMTECH free community training · Facilitator guide**

In this one-day class, learners staff the service desk at the fictional Palmline Distribution. Amaka works at the Lagos reception desk, Musa coordinates deliveries in Ibadan and Efe works remotely in accounts. Customers need receipts, staff depend on email, and everyone needs access to payslips. The same desk supports all three. The only historical case is explicitly labelled in Part 2.

**By the end, learners can**

1. Diagnose a failed print job, explain the fix respectfully and verify that the employee can serve the customer.
2. Recognise possible credential exposure, give immediate protective advice and write a factual handover to security.
3. Use an AI assistant to review related tickets, check its claims against evidence and approve an accurate employee update.

**Set up.** Share the [learner workbook](Learner-workbook.md). Keep this guide for yourself. For paired exercises, privately brief the person playing the caller. For the AI exercise, you can play the assistant using the supplied drafts. Paper and pens are sufficient.

## Part 1 — The core of enterprise IT support

**Trainer opening.** Play Amaka: “The printer is broken and a customer is waiting for a receipt.” Ask the room, “What would you say to me first?” Listen for someone who acknowledges the waiting customer and asks what happened. Let that person take the call.

**Teaching notes.** Enterprise IT support helps people across an organisation use shared technology to do their jobs. The service desk receives requests, investigates problems, records actions and brings in specialists when needed. A ticket is that written record. Here, the laptop and printers are **devices**. The **network** connects them. The sales **application** creates the receipt. Amaka’s **account** identifies her to the system. Its **permissions** determine which actions she can take. Ask which part of that chain the learners would check first and what evidence would justify their choice.

**Hidden case card — caller and facilitator only.** The previous print destination remained selected after an earlier job. Reveal each clue only when the technician asks or checks.

| When the learner… | Amaka’s reply or the observation |
|---|---|
| Asks what happened after Print | “The sales app accepted the job. Nothing came out here. I haven’t tried again.” |
| Checks whether others can print | “Musa is visiting from Ibadan. His dispatch sheet just came out of this printer.” |
| Requests permission to inspect the screen | “Yes, please. I’ll keep the receipt open.” The destination shows **Accounts**. |
| Checks what happened to the original | Efe confirms through the accounts team that one receipt printed there. A colleague secures it for return under company procedure. |
| Selects **Front Desk** and asks Amaka to print once | The correct receipt prints. Amaka hands it to the waiting customer. |

**Worked demonstration and answer key.** First let a pair try the call. Then model it: “I can see the customer is waiting. Let’s check where the receipt went before we send another copy.” Musa’s successful job makes a shared printer failure less likely. Ask, “May we look at your print window together?” Point out the saved destination: “The app remembered Accounts. Let’s choose Front Desk.” Confirm secure handling of the misplaced receipt. Ask Amaka to print once and confirm the customer has the right receipt. Avoid changing permissions or restarting a working shared printer.

**Model ticket note.** “Lagos reception could not issue a customer receipt at the counter. Another user printed successfully. With Amaka’s permission, checked the destination and found Accounts selected. Accounts secured the misplaced copy. Amaka selected Front Desk, printed once and confirmed handover to the customer. Closed.”

**Debrief.** Ask the caller which sentence made it easier to cooperate. Ask the technician which observation saved unnecessary work.

## Part 2 — Cybersecurity in enterprise IT support

**Trainer opening.** “You order lunch for the branch. The website has a familiar logo, it takes your money and the order never arrives. Which part of that experience made the site feel trustworthy?”

**Teaching notes.** Cybersecurity protects information and the systems people rely on. **Confidentiality** means only authorised people see a customer’s receipt. **Integrity** means the bank details on a supplier invoice remain accurate and authorised. **Availability** means the dispatch team can open its order system when a driver is ready to leave. Ask learners who loses money, privacy or working time when each protection fails.

**Documented case — fraudulent food-ordering services in Ghana and Nigeria.** On 19 December 2025, INTERPOL reported that investigators had disrupted a network operating across both countries. Fraudulent websites and mobile apps impersonated familiar fast-food brands. People paid for orders that never arrived. Across the case, more than 200 victims lost over US$400,000. Ghanaian authorities arrested ten suspects. The report gives neither the Nigerian share of the losses nor the identities of the affected brands. It does not establish that a genuine restaurant’s systems were breached. Ask learners what a technician can verify independently before recommending a payment link. [INTERPOL’s Operation Sentinel report](https://www.interpol.int/en/News-and-Events/News/2025/574-arrests-and-USD-3-million-recovered-in-coordinated-cybercrime-operation-across-Africa)

**Return to Palmline — paired activity.** Amaka says, “My work email won’t open. Can you reset my password?” Privately tell the caller to add, when asked what happened before the problem, “I entered my password on a page linked from an unexpected email.” If the technician moves directly to a reset, pause and release the clue. Ask everyone to revise their plan. Each pair writes a reply for Amaka and a handover for security.

**Worked demonstration.** Phishing is a deceptive message that tries to get someone to take an unsafe action. Thank Amaka for reporting. Ask her to stop interacting with the message and report it using the established internal channel. Ask what she entered and whether she approved a sign-in request, without asking for the actual password or code. Record her account. Escalate suspected exposure promptly. Before changing access, verify identity using the approved recovery procedure, such as a callback through a registered channel if policy allows. Authorised staff review sign-in activity and decide on password recovery and session revocation. Agree how the desk will update Amaka while email is unavailable.

**Answer key — employee reply.** “Thanks for telling me, Amaka. Please leave that message alone and use our usual reporting channel. I’ll refer this to security now. Before any change to your account, we’ll complete our identity check. I’ll update you on your registered work number.”

**Answer key — internal handover.** “Amaka reports entering her work password on a page reached from an unexpected email. Work email is now inaccessible. Advised her to stop interacting with the message. Possible credential exposure. Third-party access and the cause of the sign-in failure are unknown. Security to review account activity and coordinate recovery. Desk to follow up through the registered channel and verify email access after recovery.”

## Part 3 — AI in enterprise IT support

**Trainer opening.** “Amaka in Lagos, Musa in Ibadan and Efe working remotely all say payroll won’t open. What could an assistant help us write? Which fact would you still need from the person who runs payroll?”

**Teaching notes.** Artificial intelligence (AI) is software that uses learned patterns to perform tasks such as classifying reports or drafting text. **Prompt engineering** means designing the instruction: task, limits and desired output. **Context engineering** means selecting the evidence, current status, policies and permissions available for that task. **Agentic AI** goes beyond producing a single answer: it can plan steps and use permitted tools to carry them out.

**Demonstrate the difference.** Try “Fix payroll.” A plausible response is “Try restarting your laptop.” Ask why that advice ignores two branches and a remote worker. Give learners the three sanitised tickets in their workbook. Use this prompt:

> Using only the supplied tickets and any verified owner update, summarise the reported impact in one sentence. List what remains unknown, suggest one read-only check and draft a short staff update. State a cause or recovery estimate only when the owner confirms it.

**Worked output before the owner responds.** “Three users across two branches and a remote location report trouble opening payroll. Cause, wider impact and recovery time are unknown. Check the approved service-status record. Staff draft: ‘We’ve received reports of difficulty opening payroll and have asked the application owner to investigate.’” Send that last sentence only after actually contacting the owner.

**Context exercise.** Provide the separate owner update after learners mark the sample AI draft. Add it to the three ticket summaries. Include the policy “Human approval before posting” and the permission “Read ticket summaries and service status only.” This is the assistant’s context. Leave out names, payslips, bank details, staff IDs, passwords and sign-in codes. They add exposure without helping establish service availability. Use a tool approved for this purpose.

**Agent demonstration, live or on paper.** Have one learner play the agent. It reads the three summaries, proposes grouping them, checks the read-only status record and drafts an update. A second learner plays the technician: compare the grouping against the symptoms, verify the status source, approve linking the tickets and decide what to send. Give the agent only the access needed to read and draft. Payroll edits, account changes and staff-wide sending remain outside its permissions. Include the remote worker in follow-up. Prioritise by business impact and apply the same evidence standard across branches.

**Answer key.** The offline draft invents a database failure. Even after the owner confirms an interruption, the underlying cause, restoration estimate and effect on salary payments remain unknown. A suitable revised message is “The payroll application owner has confirmed an access interruption and is investigating. We’ll update this ticket when we receive a verified recovery notice.” The technician owns the message. Once the owner reports restoration, ask affected users at both branches and remotely to open payroll through their usual route and confirm they can access their own payslip. They need only report success or the error. Record results, retain open tickets for remaining failures and close verified cases.

**Final practical assessment.** Learners complete the individual shift handover at the end of the workbook. Score each criterion 0 (missing or unsafe), 1 (partly demonstrated) or 2 (demonstrated with evidence).

| Criterion | Evidence for 2 points |
|---|---|
| Logical troubleshooting | Uses the other successful print job to narrow the issue, checks the destination and verifies a correct receipt. |
| Respectful communication | Acknowledges the customer’s wait, asks permission and explains the fix without blame. |
| Security judgement | Recognises possible password exposure, gives protective advice, escalates promptly and requires identity verification before account changes. |
| AI verification | Identifies the unsupported cause, attributes confirmed impact to the owner and checks recovery before closure. |

Return one concrete revision to each learner, such as “Replace ‘the account was hacked’ with what Amaka actually reported.” Have them correct that sentence or action before handing in the ticket.

