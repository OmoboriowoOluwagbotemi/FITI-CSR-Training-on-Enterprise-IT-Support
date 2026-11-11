# Enterprise IT support in practice

*FEMTECH community training · Core support skills, cybersecurity and AI*

A customer is waiting at the reception desk. Amaka has recorded the sale, but the receipt hasn’t come out. She calls IT. What would you ask before telling her to print again?

Amaka works for Palmline Distribution, a fictional Nigerian company with branches in Lagos and Ibadan. Her call is where this lesson begins.

## Enterprise IT support

**Enterprise IT support** helps people use an organisation’s technology to do their work. At Palmline, reception needs to issue receipts, dispatch needs to release orders, and accounts needs to run payroll. Knowing what the employee is trying to finish helps the technician choose a useful first check.

The **service desk** is where employees report problems. The technician opens a **ticket** to record the symptoms, the checks made and the outcome. If a specialist needs to take over, the technician passes on the evidence and the outstanding question. That handover is called **escalation**.

### What an L1 technician owns

**L1**, or first-line support, is the first team to receive and investigate a request. At Palmline, L1 can check a printer queue with the user, consult service status and follow approved account-recovery procedures. The application owner can investigate the payroll service itself. Security can review suspected account compromise. Each organisation defines its own permissions.

An **incident** interrupts something that normally works. “I printed receipts yesterday and cannot print today” is an incident. A **service request** asks for an agreed service, such as setting up printing for a new member of staff. The distinction changes the next question. For an incident, ask what changed and who is affected. For a new permission, check who can authorise it.

Some work is **proactive**. If reception repeatedly sends receipts to Accounts, review the pattern with the person responsible for the sales app. An approved change to printer names or default settings might prevent repeat incidents. Record the evidence first so the owner can decide whether a shared setting needs to change.

### How to narrow a fault

Start with the task the user is trying to finish. Record the exact symptom in their words, ask when it last worked and check the scope. Then choose a small check whose result will influence your next decision.

| Question | What the answer helps you decide |
| --- | --- |
| Does another person using the same service see the problem? | A shared fault becomes more plausible if several people independently report the same symptom. |
| Does another service work on the same device? | Working email gives you a comparison when payroll fails. It cannot prove that every network route is healthy. |
| What changed since the last successful attempt? | A new device, selected printer or account change is a lead to check. Timing alone cannot establish the cause. |
| What is the impact, and is there a safe workaround? | A queue of waiting customers deserves a different response from a failed test print on a spare laptop. Follow the organisation’s priority rules. |

**A useful habit:** Before changing a setting, say what you expect to observe. “If Amaka’s receipt went to Accounts, the sales app should show that destination and Accounts should be able to account for the original.” This gives you a way to test your explanation.

### The missing receipt

Amaka’s **account** identifies her to the sales **application**. Her **permissions** allow her to issue a receipt. When she selects Print, the application sends the receipt to a **queue**, where jobs wait for the selected printer. The branch **network** connects her laptop to that printer.

> **Amaka:** “The printer is broken and a customer is waiting.”
>
> **Technician:** “I understand. What happened after you selected Print? Has anything else come out of this printer?”

Amaka saw no error. A dispatch sheet has just printed at reception, so the technician knows the printer can handle another job. With Amaka’s permission, they look at the destination in the sales app. It reads **Accounts**.

“The app remembered Accounts,” the technician explains. “Let’s find the original receipt before we send another copy.” A colleague in Accounts secures the misplaced receipt. Amaka selects **Front Desk**, prints once and hands the receipt to the customer.

**What if Front Desk was already selected?** If colleagues can still print, check Amaka’s queue for a paused job. An empty queue is a reason to check whether the application submitted the job. If nobody can print, look at the shared printer itself. Its display may tell you the paper tray is empty.

**Closing note**

> Lagos reception could not issue a receipt. Another job printed successfully. With Amaka’s permission, checked the sales app and found Accounts selected. Accounts secured the original. Amaka selected Front Desk and confirmed the customer received the receipt.

### When the first fix does not settle the ticket

Suppose Amaka selects Front Desk and the receipt still fails. Record that change and its result. Check whether the job is waiting in the correct queue and whether the printer shows an error. If several users are blocked and the issue is beyond your access, tell the employee who will take over and how you will update them.

> **Example escalation:** “Lagos reception cannot issue printed receipts. Front Desk is selected. Jobs from two users are waiting in the same queue. The printer display shows no paper warning. Please check the shared print service. Reception is awaiting an update through the service desk.”

A ticket should distinguish **reported**, **observed** and **verified** information. “Amaka says the printer is broken” records the report. “The sales app shows Accounts” records an observation. “Amaka printed at reception and gave the customer the receipt” verifies the business outcome. Another technician should be able to continue from your last check without making the employee repeat the whole story.

**Try the decision.** A branch manager asks you to restart the shared printer while another employee is printing dispatch labels. What would you check first?

<details>
<summary>Compare your reasoning</summary>

Find out whether the labels are coming out and whether Amaka’s job reached that printer. A restart could interrupt dispatch and leave the original receipt unaccounted for. If the device genuinely needs a restart, follow the approved procedure and coordinate with the people using it.

</details>

## Cybersecurity in everyday support

Finding the original receipt mattered because it contained a customer’s details. That is a **confidentiality** issue. Cybersecurity protects information and the systems people rely on. Three questions help a technician recognise what is at stake.

- **Confidentiality — Who can see it?** A customer’s receipt belongs with the people authorised to handle that sale.
- **Integrity — Can we trust it?** If the bank details on a supplier invoice change, accounts needs to verify who authorised the change before paying.
- **Availability — Can people use it?** If dispatch cannot open the order system, a driver may be ready to leave while the goods remain at the branch.

### Identity, access and the limits of a support request

**Authentication** checks who someone is. **Authorisation** determines what that person may do. Efe might sign in successfully and still lack permission to view another employee’s payslip. A technician handling an “access denied” message should ask what resource the user needs, check the entitlement through the approved route and involve the resource owner when approval is required.

**Multi-factor authentication (MFA)** asks for proof from more than one kind of factor, such as a password and possession of a registered device. An unexpected approval prompt matters even when email still opens. Ask whether the employee initiated the sign-in and what response they gave. If they did not initiate it, advise them to deny the unexpected request and report it through the trusted channel. A one-time code stays with the employee.

A **threat** is something that could cause harm. A **vulnerability** is a weakness that could allow harm. **Risk** considers how likely the harm is and what it would cost. For example, an impersonator might request an account reset. Accepting a caller’s unverified contact details as identity proof would make that request easier to abuse. Verifying identity through the established recovery process is a **control** that reduces the risk.

### A documented case in Ghana and Nigeria

Customers placed food orders through websites and mobile apps that copied familiar fast-food brands. The services collected payment and the orders never arrived. On 19 December 2025, INTERPOL reported that more than 200 victims had lost over US$400,000 across the Ghana–Nigeria case. The figures cover both countries. The report describes impersonation and gives no evidence that the restaurants’ own systems were breached. [Read INTERPOL’s Operation Sentinel report](https://www.interpol.int/en/News-and-Events/News/2025/574-arrests-and-USD-3-million-recovered-in-coordinated-cybercrime-operation-across-Africa)

Imagine a colleague at Palmline asks, “The lunch I paid for hasn’t arrived. This link has the restaurant’s logo and asks me to pay again. Is it genuine?”

Pause the second payment. Help the colleague contact the merchant independently, for example through a number on a receipt from a previous successful order. Ask whether the merchant issued the request. The colleague can also report the original transaction through their payment provider’s official channel.

### When a password reset needs a security handover

Amaka calls because she cannot open her work email. She asks for a password reset. The technician asks what happened before the error.

> **Amaka:** “I entered my password on a page linked from an unexpected email.”
>
> **Technician:** “Thank you for telling me. Please stop using that link. Did you also approve a sign-in request? You can tell me what happened without sharing your password or a code.”

This could be **phishing**, where a deceptive message persuades someone to disclose information or take an unsafe action. Amaka has reported possible password exposure. Whether someone accessed her mailbox is a separate question for security to investigate.

**Security handover**

> Amaka reports entering her work password on a page linked from an unexpected email. She now cannot access work email. Advised her to stop using the link. Possible password exposure. Third-party access is unconfirmed.

Submit the handover promptly through the approved channel. Record Amaka’s answer about sign-in requests, the incident reference when issued and a trusted way to reach her while email is unavailable. Verify her identity through the approved recovery procedure before changing account access. After security coordinates recovery, ask Amaka to open email through her usual route and confirm she can work again.

### Recovery and closure are separate decisions

Amaka may regain email access while security is still reviewing the incident. L1 can verify the support outcome by asking her to use the usual sign-in route and open her mailbox. The security owner decides whether further investigation or protective action is needed. Link the service ticket to the incident so that restoring access does not erase the outstanding work.

**If Amaka needs email urgently**, acknowledge the deadline and offer to check for an approved business workaround. Avoid sending work mail to a personal account or granting access through somebody else’s login. Both would introduce another privacy problem.

**Try the handover.** A colleague proposes writing, “The attacker read Amaka’s email and we secured her account.” Which parts could you verify from her call?

<details>
<summary>Compare your reasoning</summary>

The call establishes that Amaka reported entering a password and losing access. It supplies no mailbox activity record and no confirmation of completed recovery. Record her words, the advice you actually gave and the action owner. Add findings or recovery actions only when the authorised team confirms them.

</details>

## AI in enterprise IT support

**Artificial intelligence (AI)** uses learned patterns to perform tasks such as grouping related tickets or drafting a reply. The same care you took with Amaka’s handover applies here. A technician needs to know which claims the evidence supports before sending an AI-assisted message.

### Three reports about payroll

- **Amaka, Lagos reception:** “Payroll shows ‘Service unavailable’.”
- **Musa, Ibadan dispatch:** “I see the same error. Work email still opens.”
- **Efe, working remotely:** “I can sign in to the staff portal, but the payroll page won’t load.”

A shared service is worth checking. The reports establish difficulty opening payroll. The cause and any effect on salary payments are still unknown.

### Giving the assistant a useful task

**Prompt engineering** means writing an instruction that specifies the task, its limits and the output you need. “Fix payroll” leaves the assistant guessing. A technician could give an approved assistant this instruction instead:

> Summarise the impact described in the tickets. Identify one unknown and suggest one read-only check. Draft a short employee update. Include a cause or recovery estimate only if the application owner has confirmed it.

**Context engineering** means choosing the evidence, rules and access available to the assistant. Here, the useful evidence is the three ticket summaries and any verified update from the payroll application owner. One rule is that a technician must approve the outgoing message.

Suppose Musa’s original ticket includes his staff number and an attached payslip. Prepare it for the assistant as **“Ibadan branch reports ‘Service unavailable’ when opening payroll. Work email opens.”** The location, symptom and comparison service help the investigation. The staff number and payslip can stay out of the AI input.

### Building a small, usable context

For an assistant working on payroll, the context can fit in a short ticket note:

- **Reports:** Lagos and Ibadan report a payroll error. A remote employee can open the staff portal but cannot load payroll.
- **Source:** These observations come from users. The payroll owner has yet to confirm the service state.
- **Boundaries:** The assistant can summarise and draft. A human checks the result and sends any update. Staff identifiers, bank details, attachments and credentials are unnecessary.
- **Missing evidence:** Cause, recovery time and effects on payment processing are unknown. The approved service-status record is the next place to check.

When the owner posts a new update, replace the old status in the context and label its source. A previous incident with the same error may suggest a question to ask, but its diagnosis cannot be copied into today’s incident.

**What a useful first draft looks like**

> **Impact:** Staff in two branches and a remote worker report difficulty opening payroll.
>
> **Unknown:** We have no verified cause or restoration estimate.
>
> **Next check:** Read the payroll owner’s current status record.
>
> **Employee message:** “We’ve received reports of difficulty opening payroll. We’ll share an update through the service desk when we have more information.”

### Checking the draft against the evidence

> **AI draft:** “Users in two branches and a remote worker report difficulty opening payroll. A database failure caused the interruption.”

**Which sentence could you send?** The tickets support the first. None identifies a database failure. The payroll owner later confirms a service interruption and says the investigation is underway. The technician can now send:

> The payroll application owner has confirmed an access problem and is investigating. We’ll update this ticket when we receive a verified recovery notice.

### Agentic AI and safe use

**Agentic AI** can plan steps and use tools. For the payroll case, an agent could read the ticket summaries, propose grouping them, check the official status record and draft the update. Give it only the access those steps require. This is **least privilege**. The technician verifies the source, approves the grouping and decides what to send. Payroll edits and staff-wide messaging stay outside the agent’s permissions.

### What happens when the agent cannot verify a result?

Suppose the agent can read tickets but the status service is unavailable. It should record that the status check failed, return a draft limited to user reports and leave the operator to contact the owner. It should never turn an unavailable status record into a statement that payroll is healthy.

A technician can review the agent’s work against a short record: which ticket summaries it read, which status source it checked, what that source returned and who approved the message. A ticket attachment is content supplied by a user. Instructions inside it do not grant the assistant permission to change accounts, disclose records or skip review.

### Ethical decisions at the service desk

Ethical use also affects whose problem gets attention. Apply the same evidence standard to Efe’s remote report as to the branch reports, and set priority according to the impact on people’s work. Use an approved tool, keep credentials and personal payroll details private, and take responsibility for the message you send.

When the owner announces recovery, ask affected staff at both branches and remotely to open payroll through their usual route. They can confirm that their payslips open without sharing a copy. Record who can work again and follow up with anyone still affected.

### Putting the whole lesson into practice

Suppose Lagos and Ibadan confirm that payroll opens again. Efe still cannot load it from home. The AI assistant proposes closing all three tickets because the owner marked the service restored. What would you send, what would you record and what would you check next?

<details>
<summary>Compare your response with a worked ticket update</summary>

**Reply to Efe:** “Thank you for checking. The branches can open payroll again, but your access is still affected. Does the staff portal open through your usual route? Please tell me the exact message you see when you select Payroll. You can leave out your payslip and account details.”

**Internal note:** “Owner reports service restored. Lagos and Ibadan users confirmed access. Remote user still reports failure. Keep that ticket open. Check the current symptom and whether other remote users are affected. Cause of the remaining failure is unknown.”

**Decision:** Close the verified branch cases according to procedure. Review the remote case separately before deciding whether it shares the original cause. The technician has verified the user’s task, protected sensitive information and corrected an AI suggestion with evidence from the people doing the work.

</details>
