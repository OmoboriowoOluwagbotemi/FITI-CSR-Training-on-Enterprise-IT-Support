# Enterprise IT Support in Practice: Core Skills, Cybersecurity and AI

## Lesson Outcomes and Assessment

This FEMTECH community course follows the service desk at Palmline Distribution, a fictional Nigerian company with branches in Lagos and Ibadan. Amaka works at reception, Musa supports dispatch and Efe works remotely in accounts.

Students must be able to:

- Investigate a shared printer problem, communicate respectfully and confirm that the user can complete the original task.
- Recognise possible password exposure, protect the employee and document a security escalation.
- Give an AI assistant suitable instructions and evidence, identify an unsupported claim and verify an employee update before sending it.

**Assessment:** Complete the [learner workbook](Learner-workbook.md). Keep your first attempt so you can explain which observation changed your decision.

**Prerequisite knowledge:** Basic experience signing in to a computer and using an application. The activities can be completed on paper.

## Part 1. The Core of Enterprise IT Support

### 1. What Is Enterprise IT Support?

Enterprise IT support is the service that helps people use an organisation’s technology to carry out their work. A distribution company depends on computers to record sales, printers to issue receipts, email to contact suppliers and applications to manage stock and payroll. A failure in one of these services has a business consequence. A working sales laptop is of limited help to a receptionist if the customer still cannot collect a receipt.

The **service desk** is the usual point of contact when an employee needs help. The technician records the request in a **ticket**, investigates within their authority and follows up with the user. When another team needs to act, the technician passes on the facts and the outstanding question. This is called **escalation**.

### 2. How a Print Job Works

Amaka signs in with her **account** and opens the sales **application** on her laptop. Her **permissions** allow her to issue a receipt. When she selects Print, the application sends the job to the selected printer’s **queue**, where jobs wait to be processed. The branch **network** connects the laptop to the shared printer. Each step gives the technician something specific to check.

> **Workplace example:** “The printer is broken and a customer is waiting for a receipt.” The technician knows what Amaka can see. The cause still needs investigation.

| What the technician does | What the result tells us |
| --- | --- |
| Says, “I understand the customer is waiting. What happened after you selected Print?” | Amaka saw no error. Sending the job again could produce a duplicate. |
| Asks whether anyone else has printed at reception. | Musa’s dispatch sheet just printed. The shared printer can process at least one user’s jobs. |
| Asks, “May we check which printer the sales app selected?” | The destination shows Accounts. This explains why nothing appeared at reception. |
| Checks where the original went, then helps Amaka select Front Desk. | Accounts secures the misplaced receipt. Amaka prints once and confirms the customer received it. |

### 3. Technical and Social Skills in the Same Ticket

Checking the queue is a technical skill. Asking permission before looking at the screen is a social skill. Both affect the outcome. If the technician says, “You selected the wrong printer,” Amaka may feel blamed. “The application remembered Accounts. Let’s select Front Desk together” explains the cause and gives her a check she can repeat.

**Example ticket note:** “Receipt missing at Lagos reception. Another user printed successfully. With Amaka’s permission, checked the sales app and found Accounts selected. Accounts secured the original. Amaka selected Front Desk and confirmed delivery to the customer.”

**Class practical:** Work in pairs. One student plays Amaka and one takes the call. Start with only the opening complaint. Ask for evidence before proposing a fix. Close the ticket when the caller confirms the business task is complete.

## Part 2. Cybersecurity and Enterprise IT Support

### 1. What Is Cybersecurity and Why Does It Matter?

Cybersecurity protects information and the systems people use to store, process and share it. A technician makes security decisions during ordinary support work. Consider three different problems at Palmline:

| Security principle | Meaning | Example |
| --- | --- | --- |
| Confidentiality | Only authorised people can see the information. | A receipt with a customer’s details prints in another department. |
| Integrity | Information remains accurate and changes are authorised. | Someone substitutes a different account number on a supplier invoice. |
| Availability | Users can reach a service when they need it. | Dispatch cannot open the order system while a driver waits to load. |

### 2. Documented Case: Customers Paid for Food That Never Arrived

On 19 December 2025, INTERPOL reported on a fraud network operating across Ghana and Nigeria. The network used websites and mobile apps that imitated familiar fast-food brands. Customers made payments but did not receive their orders. More than 200 victims lost over US$400,000 across the case. The report does not give a separate loss figure for Nigeria or establish that the genuine restaurants’ systems were breached. [INTERPOL’s Operation Sentinel report](https://www.interpol.int/en/News-and-Events/News/2025/574-arrests-and-USD-3-million-recovered-in-coordinated-cybercrime-operation-across-Africa)

**Support question:** An employee asks whether to pay again through a link carrying the same logo. A technician can help the employee contact the merchant through an independently verified channel and report the original payment through their payment provider. A familiar logo alone cannot verify the recipient.

### 3. Workplace Example: A Password Reset Becomes a Security Incident

Back at fictional Palmline, Amaka asks for a work email password reset. When the technician asks what happened before the error, she says, “I entered my password on a page linked from an unexpected email.” This detail raises the possibility of **phishing**, a deceptive message designed to persuade someone to disclose information or perform an unsafe action.

1. Thank Amaka for reporting it. Ask her to stop interacting with the message and use the established reporting channel.
2. Ask what happened and whether she approved a sign-in request. Record her description. Keep passwords and one-time codes out of the ticket.
3. Escalate the possible exposure promptly. Verify her identity through the approved recovery procedure before changing account access.
4. Agree on a trusted follow-up channel while email is unavailable. Security can review account activity and coordinate recovery. After recovery, confirm that Amaka can open email through her usual route.

**Example handover:** “Amaka reports entering her work password on a page linked from an unexpected email. Email access now fails. Advised her to stop interacting with the message. Third-party access is unconfirmed. Security to assess account activity. Service desk to follow up through the registered work number.”

**Class practical:** Write one reply for Amaka and one handover for security. Underline the words that identify what the employee reported and what still needs verification.

## Part 3. Artificial Intelligence and Enterprise IT Support

### 1. What Is AI?

Artificial intelligence (AI) refers to systems that use learned patterns to perform tasks such as grouping similar reports or drafting a response. In enterprise support, an assistant can help a technician make sense of several tickets. A well-written answer can still contain a claim the tickets do not support.

Amaka reports that the payroll page shows “Service unavailable” in Lagos. Musa sees the same error in Ibadan but can open work email. Efe can sign in to the staff portal from home, but the payroll page will not load. The reports justify checking a shared service. They do not tell us whether salary payments have been affected.

### 2. Prompt Engineering and Context Engineering

**Prompt engineering** means designing the instruction. “Fix payroll” gives little direction. A possible answer is “Restart the laptop,” which ignores the pattern across locations. Try this instruction instead:

> Use the three ticket summaries to describe the reported impact. List one unknown and one read-only check. Draft a short employee update. Include a cause or recovery estimate only if the application owner confirms it.

**Context engineering** means selecting the evidence, rules and access the assistant needs for this task. Supply the three sanitised summaries. Add the owner’s verified status update when it becomes available. Specify that a technician approves outgoing messages. Employee names, payslips, bank details and passwords add exposure without helping diagnose availability.

**Worked example:** The assistant drafts, “Three locations report difficulty opening payroll. A database failure caused the interruption.” The first sentence summarises the tickets. The database claim has no supporting evidence. The owner then confirms an access interruption and says the investigation is underway. The technician can now write, “The payroll application owner has confirmed an access problem and is investigating. We’ll update this ticket when we receive a verified recovery notice.”

### 3. Agentic AI, Permissions and Professional Responsibility

**Agentic AI** describes a system that can plan steps and use permitted tools. In this case, an agent could read the tickets, propose grouping them, check a read-only status record and draft a message. **Least privilege** means granting only the access needed for those steps. The technician checks the proposed grouping, verifies the source and approves the reply. Reading payroll status does not require permission to edit salaries or send a company-wide message.

Use an approved assistant and give it only the information needed for the task. Apply the same checks to Efe’s remote report as to the branch reports. When the owner announces recovery, ask an affected user at each location to open their own payslip through the normal route. Record whether access works. Users can confirm success without sharing their payslips.

### 4. Practical Assessment and Review

Use the [learner workbook](Learner-workbook.md) to complete the three tickets. For the payroll exercise, you can use the printed AI draft and owner update without an AI account.

| Skill | Evidence students should produce |
| --- | --- |
| Logical troubleshooting | A check that narrowed the printer problem and confirmation that the customer received the receipt. |
| Professional communication | The actual words used to acknowledge the delay, ask permission and explain the fix. |
| Security judgement | A factual handover naming the exposure, the immediate advice and the team taking the next action. |
| AI verification | The unsupported claim, a corrected employee message and the check required before closing the ticket. |

**Self-check:** Can another technician read your notes and tell what happened, what you verified, what remains unknown and who owns the next action?
