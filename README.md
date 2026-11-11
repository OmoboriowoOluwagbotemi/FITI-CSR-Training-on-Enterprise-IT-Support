# Enterprise IT Support in Practice: Core Skills, Cybersecurity and AI

**FEMTECH community training**

The workplace examples follow Palmline Distribution, a fictional Nigerian company. Amaka works at reception in Lagos, Musa supports dispatch in Ibadan and Efe works remotely in accounts.

## Part 1. The Core of Enterprise IT Support

### 1. What Is Enterprise IT Support?

Enterprise IT support is the service that helps people use an organisation’s technology to carry out their work. A distribution company depends on computers to record sales, printers to issue receipts, email to contact suppliers and applications to manage stock and payroll. A failure in one of these services has a business consequence. A working sales laptop is of limited help to a receptionist if the customer still cannot collect a receipt.

The **service desk** is the usual point of contact when an employee needs help. The technician records the request in a **ticket**, investigates within their authority and follows up with the user. When another team needs to act, the technician passes on the facts and the outstanding question. This is called **escalation**.

### 2. How a Print Job Works

Amaka signs in with her **account** and opens the sales **application** on her laptop. Her **permissions** allow her to issue a receipt. When she selects Print, the application sends the job to the selected printer’s **queue**, where jobs wait to be processed. The branch **network** connects the laptop to the shared printer. Each step gives the technician something specific to check.

> **Workplace example:** “The printer is broken and a customer is waiting for a receipt.” The technician knows what Amaka can see. The cause still needs investigation.

**Before you read on:** What could you check without asking Amaka to send another copy?

| What the technician does | What the result tells us |
| --- | --- |
| Says, “I understand the customer is waiting. What happened after you selected Print?” | Amaka saw no error. Sending the job again could produce a duplicate. |
| Asks whether anyone else has printed at reception. | Musa’s dispatch sheet just printed. The shared printer can process at least one user’s jobs. |
| Asks, “May we check which printer the sales app selected?” | The destination shows Accounts. This explains why nothing appeared at reception. |
| Checks where the original went, then helps Amaka select Front Desk. | Accounts secures the misplaced receipt. Amaka prints once and confirms the customer received it. |

### 3. Technical and Social Skills in the Same Ticket

**What if Front Desk was already selected?** Ask whether another employee can print to it now. If Musa’s sheet comes out, open the queue with Amaka’s permission and look for her receipt. A paused job gives you a specific lead. If the queue is empty, check whether the sales app actually submitted the job. If nobody can print, check the shared printer’s display for an error, such as an empty paper tray. Before retrying, account for the first job so the customer’s details do not print twice.

Checking the queue is a technical skill. Asking permission before looking at the screen is a social skill. Both affect the outcome. If the technician says, “You selected the wrong printer,” Amaka may feel blamed. “The application remembered Accounts. Let’s select Front Desk together” explains the cause and gives her a check she can repeat.

**Example ticket note:** “Receipt missing at Lagos reception. Another user printed successfully. With Amaka’s permission, checked the sales app and found Accounts selected. Accounts secured the original. Amaka selected Front Desk and confirmed delivery to the customer.”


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

**Service-desk question:** A colleague says, “I paid for lunch, but the order hasn’t arrived. This link has the restaurant’s logo and asks me to pay again. Can you check it?” How could you check who sent the request without using the link?

**Worked response:** “Let’s hold off on the second payment. Do you have a receipt from a previous order with the restaurant’s contact number?” Use an independently verified contact to ask whether the merchant issued the request. Help the employee report the first payment to their provider through its official channel. Record what each party confirms. A copied logo tells you how a page looks, but it cannot establish who receives the payment.

### 3. Workplace Example: A Password Reset Becomes a Security Incident

Back at fictional Palmline, Amaka asks for a work email password reset. When the technician asks what happened before the error, she says, “I entered my password on a page linked from an unexpected email.” This detail raises the possibility of **phishing**, a deceptive message designed to persuade someone to disclose information or perform an unsafe action.

1. Thank Amaka for reporting it. Ask her to stop interacting with the message and use the established reporting channel.
2. Ask what happened and whether she approved a sign-in request. Record her description. Keep passwords and one-time codes out of the ticket.
3. Escalate the possible exposure promptly. Verify her identity through the approved recovery procedure before changing account access.
4. Agree on a trusted follow-up channel while email is unavailable. Security can review account activity and coordinate recovery. After recovery, confirm that Amaka can open email through her usual route.

| What the technician says to Amaka | What the technician records for security |
| --- | --- |
| “Thank you for telling me, Amaka. Please stop using that link. I’ll refer this to security now. Keep your password and sign-in codes private. Let’s agree how I can reach you while email is unavailable.” | “Amaka reports entering her work password on a page linked from an unexpected email. She reports that email access now fails. Advised her to stop using the link. Possible password exposure. Third-party access is unconfirmed.” |

**When can you write “Referred to security”?** Add it after you submit the handover through the approved channel. Include the incident reference if one was issued and record the agreed follow-up route. Until then, escalation is a next action.


## Part 3. Artificial Intelligence and Enterprise IT Support

### 1. What Is AI?

Artificial intelligence (AI) refers to systems that use learned patterns to perform tasks such as grouping similar reports or drafting a response. In enterprise support, an assistant can help a technician make sense of several tickets. A well-written answer can still contain a claim the tickets do not support.

Amaka reports that the payroll page shows “Service unavailable” in Lagos. Musa sees the same error in Ibadan but can open work email. Efe can sign in to the staff portal from home, but the payroll page will not load. The reports justify checking a shared service. They do not tell us whether salary payments have been affected.

### 2. Prompt Engineering and Context Engineering

**Prompt engineering** means designing the instruction. “Fix payroll” gives little direction. A possible answer is “Restart the laptop,” which ignores the pattern across locations. Try this instruction instead:

> Use the three ticket summaries to describe the reported impact. List one unknown and one read-only check. Draft a short employee update. Include a cause or recovery estimate only if the application owner confirms it.

**Context engineering** means selecting the evidence, rules and access the assistant needs for this task. Supply the three sanitised summaries. Add the owner’s verified status update when it becomes available. Specify that a technician approves outgoing messages. Employee names, payslips, bank details and passwords add exposure without helping diagnose availability.

**Decision question:** The assistant drafts, “Users in two branches and a remote worker report difficulty opening payroll. A database failure caused the interruption.” Which sentence could you send now? What evidence would you need for the other?

**Worked answer:** The first sentence is supported by the tickets. The second needs a verified diagnosis. The application owner then posts, “We confirm an interruption affecting payroll access. Investigation is underway.” That update confirms the interruption while leaving the cause open. The technician can now write, “The payroll application owner has confirmed an access problem and is investigating. We’ll update this ticket when we receive a verified recovery notice.”

### 3. Agentic AI in Enterprise IT Support

**Agentic AI** describes a system that can plan steps and use permitted tools. In this case, an agent could read the tickets, propose grouping them, check a read-only status record and draft a message. **Least privilege** means granting only the access needed for those steps. The technician checks the proposed grouping, verifies the source and approves the reply. Reading payroll status does not require permission to edit salaries or send a company-wide message.

### 4. Ethical and Safe Use of AI

**Which details belong in the assistant’s context?** Consider Musa’s fictional ticket before and after preparing it for an approved assistant.

| Original ticket | Input for the payroll investigation |
| --- | --- |
| “I’m in Ibadan, staff number F-204. Payroll says ‘Service unavailable’. Work email still opens. I’ve attached my payslip.” | “Ibadan branch: payroll shows ‘Service unavailable’. Work email opens.” |

The branch helps compare reports, the exact error identifies the symptom, and working email gives the technician another service to compare. Leave out the staff number and attachment. Musa only tested email, so his summary should make no claim about whether he can access the staff portal.

Use an approved assistant and give it only the information needed for the task. Apply the same checks to Efe’s remote report as to the branch reports. Set ticket priority according to business impact. The technician who sends an AI-assisted message is responsible for checking its accuracy. When the owner announces recovery, ask an affected user at each location to open their own payslip through the normal route. Record whether access works. Users can confirm success without sharing their payslips.
