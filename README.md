# Enterprise IT support in practice

*FEMTECH community training · Core support skills, cybersecurity and AI*

A customer is waiting at the reception desk. Amaka has recorded the sale, but the receipt hasn’t come out. She calls IT. What would you ask before telling her to print again?

Amaka works for Palmline Distribution, a fictional Nigerian company with branches in Lagos and Ibadan. Her call is where this lesson begins.

## Enterprise IT support

**Enterprise IT support** helps people use an organisation’s technology to do their work. At Palmline, reception needs to issue receipts, dispatch needs to release orders, and accounts needs to run payroll. Knowing what the employee is trying to finish helps the technician choose a useful first check.

The **service desk** is where employees report problems. The technician opens a **ticket** to record the symptoms, the checks made and the outcome. If a specialist needs to take over, the technician passes on the evidence and the outstanding question. That handover is called **escalation**.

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

## Cybersecurity in everyday support

Finding the original receipt mattered because it contained a customer’s details. That is a **confidentiality** issue. Cybersecurity protects information and the systems people rely on. Three questions help a technician recognise what is at stake.

- **Confidentiality — Who can see it?** A customer’s receipt belongs with the people authorised to handle that sale.
- **Integrity — Can we trust it?** If the bank details on a supplier invoice change, accounts needs to verify who authorised the change before paying.
- **Availability — Can people use it?** If dispatch cannot open the order system, a driver may be ready to leave while the goods remain at the branch.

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

### Checking the draft against the evidence

> **AI draft:** “Users in two branches and a remote worker report difficulty opening payroll. A database failure caused the interruption.”

**Which sentence could you send?** The tickets support the first. None identifies a database failure. The payroll owner later confirms a service interruption and says the investigation is underway. The technician can now send:

> The payroll application owner has confirmed an access problem and is investigating. We’ll update this ticket when we receive a verified recovery notice.

### Agentic AI and safe use

**Agentic AI** can plan steps and use tools. For the payroll case, an agent could read the ticket summaries, propose grouping them, check the official status record and draft the update. Give it only the access those steps require. This is **least privilege**. The technician verifies the source, approves the grouping and decides what to send. Payroll edits and staff-wide messaging stay outside the agent’s permissions.

Ethical use also affects whose problem gets attention. Apply the same evidence standard to Efe’s remote report as to the branch reports, and set priority according to the impact on people’s work. Use an approved tool, keep credentials and personal payroll details private, and take responsibility for the message you send.

When the owner announces recovery, ask affected staff at both branches and remotely to open payroll through their usual route. They can confirm that their payslips open without sharing a copy. Record who can work again and follow up with anyone still affected.
