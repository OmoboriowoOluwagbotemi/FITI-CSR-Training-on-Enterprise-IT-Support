# Enterprise IT Support in Practice

**FEMTECH Community Training · Ilorin, Kwara State**

Enterprise IT support is not only about repairing computers. It is the organised work of keeping people, devices, accounts, applications, networks and information available for the work of an organisation. It combines technical troubleshooting, security awareness, documentation, communication and professional judgement.

The examples in this note are teaching scenarios. The Government House examples are fictional classroom exercises set in Kwara State. They are not claims about the actual systems, security controls or procedures of Kwara State Government House. Use invented names, invented ticket numbers and a training laptop during a demonstration.

## What enterprise IT support means

Enterprise means an organisation with shared people, processes, technology and responsibilities. A small office may have one person who helps everyone. A larger organisation may have a service desk, desktop support, systems administrators, network engineers, cybersecurity staff, vendors and service owners. The names and team sizes change, but the purpose is the same: help the organisation use technology safely and reliably.

Enterprise IT support is the coordinated work of:

- setting up and maintaining computers, mobile devices, printers and other endpoints;
- supporting operating systems, business applications, email, file storage and collaboration tools;
- helping users with accounts, passwords, multi-factor authentication and approved access;
- connecting users to wired and wireless networks, shared printers and other services;
- diagnosing incidents, fulfilling service requests and restoring normal work;
- recording what happened so another technician can continue the work;
- protecting confidentiality, integrity and availability during every support action;
- escalating work that needs higher permission, specialist knowledge, a supplier or a service owner.

The aim is not to make a device appear to work for five minutes. The aim is to restore the user’s work, protect the organisation while doing it, explain what was found and leave useful evidence for the next person.

### What an IT support officer does in a normal week

An IT support officer may:

- receive a call, message, email or ticket from an employee;
- ask what the employee was trying to do and what changed;
- identify whether one person, a team or the whole organisation is affected;
- reproduce or observe the symptom and check the simplest safe causes;
- troubleshoot a laptop, desktop, printer, projector, phone, application or account;
- install an approved update or application;
- create, disable or modify access only after identity and authorisation are verified;
- check a cable, power source, network connection, queue, service status or error message;
- guide a user patiently, including a user who is worried or not technical;
- document observations, actions, evidence, limitations and the next owner;
- refer a suspected security event without deleting evidence or making unsupported claims;
- follow up after recovery and confirm that the user can complete the original task.

Every action has an operational and a human side. A technician may know how to clear a print queue, but still lose trust by blaming the user, exposing a private document or closing the ticket before the user can complete the work.

### The difference between an incident and a service request

An **incident** is an interruption or reduction in an existing service. A staff member who used the printer yesterday but cannot print today has an incident.

A **service request** is a request for an agreed service. A new employee who needs an approved account, a standard application or access to an authorised printer has a service request.

The difference helps the support team choose the right workflow. Both still need a clear owner, identity checks when relevant, a record of the work and a useful update to the requester.

### A ticket that another technician can continue

A useful ticket separates what the user reported from what the technician verified.

**Reported:** what the user says happened.

**Observed:** what the technician can see or reproduce.

**Verified:** what a trusted check confirms.

**Unknown:** what has not yet been checked or cannot be concluded.

Capture:

- requester and safe contact method;
- date and time;
- business location or team;
- original task and business impact;
- affected device, application, queue or account;
- exact error message where possible;
- what changed before the problem;
- what still works;
- checks already completed;
- action taken and result;
- privacy or security concern;
- next action, owner and update time.

Do not write “the server is broken” when the only evidence is that one user cannot print. Write “one user reports two jobs waiting in the Reception queue; another queue printed a test page; server cause is not verified.”

### When a ticket can close

Restoring part of a service does not automatically close every related ticket. Close a ticket only when:

- the original user task works again, or the requester accepts an agreed workaround;
- the action taken and evidence are recorded;
- any privacy or security concern has an owner;
- the user or service owner has been updated;
- no required approval or follow-up is still pending.

For example, if three officers report sign-in problems and all three can now sign in, those tickets can be closed after confirmation. If one officer can sign in but still cannot submit a record, keep that ticket open and capture the exact error, time and application owner. A service owner saying “the platform is back” does not prove that every user’s original task works.

## Where support responsibility changes

Titles vary between organisations. The following levels describe responsibility, not a guarantee that every employer uses exactly the same structure.

### Level 1 — service desk and first-line support

L1 is the first trusted point of contact. The L1 officer listens, verifies the requester where necessary, performs approved first checks, follows known procedures, resolves common problems and records the result. L1 should know when to stop and escalate.

Skills to practise:

- professional greeting and focused questioning;
- Windows or Linux basics, files, folders, settings and common applications;
- password and multi-factor support using approved identity checks;
- basic printer, audio, display, browser and connectivity checks;
- reading an error message without guessing its cause;
- ticket writing and clear handover;
- knowing what information must not be copied into a ticket;
- basic security awareness and incident escalation.

### Level 2 — desktop, application and systems support

L2 investigates problems that require deeper access or broader testing. L2 may compare device configuration, inspect logs, examine a shared service, test permissions, work with a network team or coordinate with a vendor.

Skills to practise:

- endpoint configuration and operating-system administration;
- services, processes, drivers, updates and event logs;
- IP addressing, DNS, DHCP, Wi-Fi and network troubleshooting;
- identity groups, permissions and access reviews;
- application configuration and database or file-share dependencies;
- change control, rollback planning and technical documentation;
- safe collection of evidence for a security or availability incident.

### Level 3 — engineering and specialist support

L3 investigates recurring, complex or high-impact failures. L3 may design a lasting fix, change architecture, automate a repetitive task, coordinate a supplier or lead a major incident review.

Skills to practise:

- systems, network, cloud or application architecture;
- scripting and automation with review and change control;
- performance analysis and capacity planning;
- root-cause analysis and problem management;
- security engineering, monitoring and recovery;
- risk assessment, stakeholder communication and technical leadership.

The same person may perform more than one level in a smaller Ilorin organisation. Level is about the complexity, authority and impact of the work, not only a job title.

## The skills that open the door

### Operating systems and endpoint basics

Learn how to work with user profiles, permissions, storage, processes, services, updates, drivers, device manager, event logs, backups and recovery options. Practise with a legal training computer or virtual machine. Do not experiment on an employer’s live device without approval.

### Troubleshooting

Use a repeatable method:

- define the user’s original task;
- establish scope and impact;
- reproduce or observe the symptom;
- separate facts from assumptions;
- check recent changes;
- start with safe, likely causes;
- change one relevant thing at a time;
- test the original task;
- document the result and the remaining uncertainty.

Troubleshooting is reasoning under pressure. It is not random clicking.

### Networking

Understand the path between a user and a service: device, Wi-Fi or cable, switch or access point, IP address, gateway, DNS, firewall, application and destination service. Learn what common commands and tools are for, such as checking link status, address configuration, name resolution, reachability and a service port. Use them only within authorised scope.

### Accounts, identity and access

Know the difference between authentication and authorisation. Authentication asks, “Who are you?” Authorisation asks, “What are you allowed to do?” A support officer must not bypass identity checks because the caller sounds senior or urgent.

### Documentation and service management

Support work becomes an organisational capability when it is documented. Readable tickets, knowledge articles, asset records, change notes, escalation paths and closure notes reduce repeated work and make accountability possible.

### Communication, empathy and professional ethics

Good support language is calm, specific and respectful:

- “I understand the meeting is about to start. I will first confirm where the job was sent.”
- “I can see one queue is working, so I will not announce that all printing is down.”
- “I have not verified the cause yet. I will update you by 10:30 and tell you who owns the next check.”
- “Please do not send the visitor list in this chat. I only need the error text.”

Empathy is not promising an outcome that has not been verified. It is recognising the impact, explaining the next safe action and keeping the person informed.

Professional ethics include confidentiality, honesty about uncertainty, respect for access boundaries, accurate records, non-discrimination and responsible use of organisational data. A technician must not open a private file merely because the file is on a shared computer.

## Career routes from IT support

Enterprise support is a foundation for several technology careers. A portfolio should show evidence, not only course certificates.

| Direction | Support foundation | Evidence to build |
| --- | --- | --- |
| Systems administration | operating systems, accounts, services, backups | a documented lab, safe change record and recovery test |
| Network support | addressing, DNS, Wi-Fi, switches, firewalls | a small network diagram and troubleshooting report |
| Cybersecurity | identity, patching, logs, phishing handover, CIA | a security incident report using fictional data |
| Identity and access management | authentication, authorisation, groups, MFA | an access request and approval workflow |
| Endpoint security | devices, updates, antivirus, hardening | a baseline checklist and before/after evidence |
| Cloud or application support | service dependencies, monitoring, permissions | a service map and incident review |
| Automation and AI operations | documentation, APIs, validation, guardrails | a reviewed automation or AI-assisted runbook |

### Opportunities in Nigeria and beyond

In Nigeria, support work appears in internal IT teams, banks, schools, hospitals, consulting firms, telecommunications, oil and gas, public-sector organisations, software companies and managed-service providers. Lagos and Abuja often have more advertised roles because many corporate headquarters are there. Ilorin, Ibadan, Kano, Benin and other cities also need people who can support local offices, branches, campuses and service providers. Remote and hybrid roles may widen the search, but they still require reliable communication and evidence of skill.

One Ilorin advertisement for an IT Support Officer listed **₦150,000 per month**, with HMO, pension, 13th-month pay and leave allowance. It required qualifications and NYSC completion specific to that employer. This is an example of one vacancy, not a universal Nigerian salary or a Government House pay scale. [Ilorin vacancy](https://www.profolio.ng/jobs/kennedia-consulting-limited/it-support-officer-ilorin) · [Advert with closing date](https://mail.betajob.ng/public/job/it-support-officer-ilorin-vs6hT1)

International figures are reference points, not promises. Read the role, city, tax, hours, benefits, work authorisation and experience requirement before comparing currencies.

| Market and role reference | Published figure | How to read it |
| --- | --- | --- |
| United Kingdom, IT support technician | £24,000 starter to £36,000 experienced yearly | National Careers Service range; the exact vacancy may differ |
| Germany, IT support | about €36,000 starting; €39,200 gross annual median | StepStone figures; gross pay is before deductions |
| Canada, help desk technician | C$33.78 hourly national median | Job Bank wage report; location and experience change the result |
| United States, computer user support specialist | US$61,860 median annual wage | US BLS occupational figure; not a guarantee for an entry-level offer |

[UK National Careers Service](https://nationalcareers.service.gov.uk/job-profiles/it-support-technician) · [StepStone Germany](https://www.stepstone.de/gehalt/IT-Support.html) · [Canada Job Bank](https://www.on.jobbank.gc.ca/wagereport/occupation/3761) · [US Bureau of Labor Statistics](https://www.bls.gov/ooh/computer-and-information-technology/computer-support-specialists.htm)

## The support demonstration: an attendance sheet that will not print

This is a fictional training scenario. The purpose is to demonstrate technical investigation, communication, privacy and documentation together.

### The situation

At the fictional Kwara State Government House, an officer is preparing an attendance sheet for a meeting. The officer says:

> “Good morning, ICT. The meeting is about to start. I clicked Print twice, but the sheet has not come out. Another officer said a test page printed through the Reception queue.”

Do not begin by restarting the printer or clicking Print again. First understand the original task and avoid creating uncontrolled copies of personal information.

### The support conversation

Start with acknowledgement:

> “I understand the meeting is about to start. I will help you check where the job went and whether it is safe to retry.”

Ask focused questions:

- Which application produced the attendance sheet?
- Which printer or queue did you select?
- Did the application show a confirmation or an error?
- Did the job appear in the print queue?
- Does the user see the printer, or are they working offline?
- Did any other user print successfully through the same queue?
- Was the sheet already printed, collected, cancelled or left uncollected?
- Does the sheet contain personal or confidential information?

Request permission before viewing the user’s screen or document. Ask the user to read the error text rather than sending the full attendance sheet into an unapproved chat.

### The technical path

Check the selected destination in the application. The successful test page tells us that the physical device and at least part of the Reception path may be working. It does not prove that the attendance application selected Reception, that the user’s job reached the queue, or that every job was printed.

Check the visible queue with the user’s permission. Record each relevant job as **printed**, **queued**, **cancelled** or **unknown** according to evidence. Two clicks prove two print requests were made; they do not prove that two copies exist.

If the application selected Protocol instead of Reception:

- stop sending new copies;
- ask the appropriate staff member to secure or account for the earlier Protocol job;
- select the approved Reception destination;
- send one test page or a non-sensitive test document;
- confirm the original attendance-sheet task with the user;
- record what was verified and what remains unknown.

If Reception has several users failing:

- record the queue name, affected users, last successful test and business impact;
- check the approved service status or contact the next support level;
- do not claim that the entire organisation is affected without evidence.

If the printer reports a paper, toner, hardware or network error, capture the exact message and follow the approved escalation path. Do not open equipment or change network settings unless the role and procedure allow it.

### The ticket

> **Reported:** User clicked Print twice for an attendance sheet and did not receive it.
> **Observed:** Another user produced a test page through Reception. The original application showed Protocol selected.
> **Verified:** One Protocol job was secured by the authorised staff member. Reception produced one non-sensitive test page.
> **Unknown:** The final outcome of the second Protocol job has not been confirmed.
> **Action:** User sent one approved test sheet through Reception and confirmed the task completed.
> **Security note:** Attendance information was not attached to the ticket.
> **Next owner:** ICT will confirm the unresolved Protocol job with the queue owner.

### What the demonstration teaches

The technical skill is checking destination, queue, status and original task. The social skill is reducing pressure without blaming the user. The security skill is preventing unnecessary copies and protecting personal information. The service-management skill is leaving a record another person can trust.

## Cybersecurity in everyday support

### What cybersecurity means

Cybersecurity is the practice of protecting information, devices, accounts, applications and services from unauthorised access, misuse, alteration, destruction and disruption. It is not only the work of a security team. IT support is often the first place where a suspicious sign-in, lost device, unexpected prompt, malicious attachment or unusual account behaviour is reported.

Security should be built into ordinary support work:

- verify the requester before changing access;
- use approved channels for passwords, codes and sensitive records;
- apply updates and secure configurations through authorised processes;
- restrict access to what the role needs;
- preserve useful evidence when something may be a security incident;
- escalate quickly when the impact or risk is uncertain;
- communicate facts, not dramatic conclusions.

### The CIA triad

The CIA triad is a simple way to reason about what must be protected.

| Principle | Meaning | Everyday support example |
| --- | --- | --- |
| Confidentiality | Information is seen only by authorised people | Do not attach an attendance list to a public support chat |
| Integrity | Information remains accurate and changes are authorised | Confirm the approved owner before adding a guest to a list |
| Availability | An authorised user can access a service when needed | Restore or escalate a reception printer before a meeting |

IT support helps preserve all three. A misplaced printout can be a confidentiality issue. An unauthorised guest-list edit can be an integrity issue. A failed queue can be an availability issue. One event can affect more than one principle.

### Threats, vulnerabilities and threat actors

A **threat** is a possible cause of harm. A **vulnerability** is a weakness that can be exploited. An **attack** is an attempt to exploit a weakness. A **threat actor** is the person, group or process behind the attempt. A **risk** combines likelihood and impact. An **indicator** is an observable sign that helps investigation.

Threat actors may include:

- criminals seeking money or credentials;
- fraudsters impersonating a trusted brand or official;
- insiders misusing legitimate access;
- careless or compromised accounts;
- hacktivists or hostile groups seeking disruption;
- accidental actions that expose or alter information.

The label is less important than the first safe response. Record what was observed, protect the person and service, and refer the event to the authorised security or incident team.

### Attacks against confidentiality, integrity and availability

| Attack or concern | CIA impact | First-line support response |
| --- | --- | --- |
| Phishing or fake sign-in page | Confidentiality and account integrity | Stop the unsafe interaction, record what was entered, escalate possible credential exposure and follow the account-protection procedure |
| Password reuse or credential theft | Confidentiality and integrity | Do not ask for the password; verify identity through the approved process and refer suspicious access |
| Unauthorised list or record change | Integrity | Preserve the reported state, check approval and logs through authorised channels, and avoid overwriting evidence |
| Malware or ransomware | Availability, integrity and possibly confidentiality | Isolate or disconnect only according to procedure, preserve evidence and escalate immediately |
| Lost or stolen device | Confidentiality and availability | Report quickly, use the approved device and account response, and do not search personal content unnecessarily |
| Denial of service or queue overload | Availability | Capture scope, timing and affected service, apply approved continuity steps and escalate |
| Social engineering by phone or message | All three | Slow down, verify independently and refuse to bypass approval because of urgency or status |

### A relatable Nigerian case

In an Operation Sentinel report published on 19 December 2025, INTERPOL described a fraud network operating in Ghana and Nigeria that impersonated familiar food brands through websites and mobile applications. More than 200 victims lost over US$400,000 across the case. The report described fraudulent ordering and payment collection; it did not say that the genuine restaurants’ internal systems were breached.

The connection to IT support is practical. An employee may contact support after receiving a payment link, a sign-in prompt or a message that appears to come from a familiar organisation. A support officer should help the employee stop, avoid a second payment, reach the genuine organisation through an independently obtained channel, preserve the message and report it through the approved process.

[INTERPOL’s Operation Sentinel report](https://www.interpol.int/en/News-and-Events/News/2025/574-arrests-and-USD-3-million-recovered-in-coordinated-cybercrime-operation-across-Africa)

### The urgent guest-list request

In this fictional exercise, a caller says:

> “Please add the guest now. Approval will follow. The guest is waiting.”

The caller may be genuine. The request may still be unauthorised. Authentication answers who the person is. Authorisation answers whether the person has approval to make that change.

A professional response is:

> “I understand the guest is waiting. I will contact the designated list owner through our usual channel and update reception. I will not change the list until the required approval is recorded.”

Ticket note:

> “Requested addition to the guest list. Requester identity check completed. Business authorisation pending. List unchanged. Designated owner contacted through the approved channel.”

Urgency is a reason to use the escalation path quickly. It is not a replacement for approval.

### Controls that protect the organisation

Controls can be described by how they are implemented:

- **Managerial controls:** policies, risk decisions, roles, approvals and training;
- **Operational controls:** onboarding, access reviews, incident response, backups, visitor procedures and awareness;
- **Technical controls:** MFA, least privilege, endpoint protection, logging, encryption, segmentation and secure configuration;
- **Physical controls:** locks, access cards, secure rooms, cable protection and disposal of printed records.

Controls can also be described by their purpose:

- **Directive:** tells people what is required;
- **Deterrent:** discourages misuse;
- **Preventive:** stops or reduces an unwanted event;
- **Detective:** identifies an event or change;
- **Corrective:** fixes the condition;
- **Recovery:** restores service or trusted data;
- **Compensating:** provides an approved alternative when the usual control cannot operate.

Example for the fictional attendance list:

| Risk | Control | CIA benefit |
| --- | --- | --- |
| Anyone can edit the list | Role-based access and owner approval | Integrity |
| A stolen password is used | MFA and sign-in monitoring | Confidentiality and integrity |
| A queue produces uncontrolled copies | Restricted queue access and secure collection | Confidentiality |
| The list is deleted or corrupted | Versioned backup and tested recovery | Availability and integrity |
| A suspicious change is not noticed | Reviewed audit logs and alerting | Integrity and accountability |

Security is stronger when controls work together. A policy without enforcement may fail. A technical control without a recovery plan may leave the organisation unable to work. A support officer does not need to design every control, but must know how daily actions support or weaken them.

## AI in enterprise IT support

### What artificial intelligence means

Artificial intelligence is a broad term for systems that perform tasks usually associated with human cognitive work, such as recognising patterns, classifying information, generating text, answering questions or recommending an action. AI can help a support team search a knowledge base, group similar tickets, summarise a long history, draft a response or suggest possible checks.

AI is not an authority. A fluent answer can be wrong, incomplete, biased or based on information that is out of date. The support officer remains responsible for checking the source, protecting data, following policy and deciding whether a change is safe.

### A simple view of an artificial neural network

An artificial neural network is a machine-learning model made from connected computational units arranged in layers. During training, the model adjusts numerical weights so that it becomes better at recognising patterns in examples. A language model uses patterns in data to predict a useful continuation of text.

This does not mean the model has experienced the ticket, visited the office or understood the user as a human colleague would. It produces an output from learned patterns and the instructions and data provided. That is why evidence, context and human review matter.

### Prompt engineering

Prompt engineering is the deliberate design of an instruction so an AI system understands the task, audience, limits, evidence and desired output.

A weak prompt is:

> “How do I troubleshoot a printer?”

A stronger support prompt is:

> “You are helping an L1 technician. A user cannot print an attendance sheet from a desktop application. Another user printed a non-sensitive test page through the Reception queue. The application may have selected Protocol. Give safe read-only checks first, identify what is unknown, protect personal data, and state when to escalate. Do not assume the cause.”

A useful prompt usually states:

- role and task;
- relevant facts;
- desired format and audience;
- constraints and safety boundaries;
- what the assistant must not assume;
- when a human approval is required.

### Context engineering

Context engineering is the deliberate selection, organisation and protection of the information an AI system needs to produce a useful answer. More context is not automatically better. Irrelevant or sensitive information can create confusion and privacy risk.

Raw fictional ticket:

> “I’m Tola, ID TR-04. My attendance list is attached. Two jobs are waiting in the Reception queue.”

Prepared support context:

> “Service: Reception printing. Symptom: two jobs waiting. Scope: one requester; another queue produced a test page. Suspected issue: destination selection. Business impact: attendance sheet delayed. Sensitive data: do not include the attached list. Required output: safe checks, unknowns and escalation point.”

The prepared version gives the model useful facts without copying a person’s identity or the contents of a personal list. Context should be current, authorised, relevant, minimised and labelled with its source.

### Context-rich printer troubleshooting

Instead of writing only “How do I fix a printer?”, a technician can provide:

- printer model and approved asset identifier;
- queue name and office location;
- operating system and application;
- exact error text;
- whether the job is queued, paused, cancelled or unknown;
- whether another user or another queue can print;
- time of the last successful test;
- recent approved change;
- business impact;
- checks already performed;
- information that must not be shared.

For example:

> “Fictional training record. Asset PRN-014, Reception queue, Windows 11, attendance application, two jobs waiting at 09:05, non-sensitive test page succeeded at 09:08, Protocol queue was selected by the application, no printer error displayed. Do not use or request the attached attendance list. Suggest read-only checks, list unknowns and state when to escalate.”

The model can now reason about scope and next checks. It still cannot prove the job status, change the queue or declare the root cause without evidence.

### Agentic AI

Agentic AI describes an AI system that can pursue a goal through a sequence of steps, use approved tools or data sources, observe results and decide what to do next within defined limits. In IT support, an agent might:

- read sanitised ticket fields;
- retrieve an approved troubleshooting article;
- check an authorised service-status record;
- compare the result with the ticket;
- draft an update;
- stop and request human approval before sending or changing anything.

A safe agentic workflow has:

- a clearly defined purpose;
- approved data sources and tools;
- least-privilege permissions;
- a list of actions it may and may not take;
- validation and stopping conditions;
- an audit trail of sources, steps and outputs;
- human approval for sensitive communication or changes;
- a failure path when a tool is unavailable or evidence conflicts.

In this classroom example, the agent is not connected to a real Government House system. The class manually supplies fictional reports and reviews the draft. A production integration would need separate authorisation, testing, monitoring, privacy review and change control. Tools such as Codex or Claude Pro can help draft, explain or transform information, but they do not automatically receive permission to access an organisation’s systems.

### Human review of an AI-generated update

Fictional reports:

- two staff report jobs waiting in Reception;
- a different office queue can print;
- the approved status record says: “Reception queue paused. Other office queue available. Investigation continues.”

AI draft:

> “All Government House printing is down. The central server failed. We expect service back shortly.”

Review each claim:

- “Two staff have a Reception printing problem” — supported by the reports;
- “All printing is down” — contradicted by the working office queue;
- “The central server failed” — unverified;
- “We expect service back shortly” — unverified because no owner gave an estimate.

A safer update is:

> “The Reception print queue is currently paused. Another office queue is available. ICT is investigating; please contact the desk before sending sensitive documents to an alternative printer.”

The update uses the approved status record, avoids an invented cause and tells staff what to do. A human owner still decides whether and where to send it.

### Ethical and safe use of AI

Use AI responsibly:

- **Privacy:** remove names, IDs, visitor lists, passwords, tokens, private messages and unnecessary attachments. Use an approved enterprise tool for organisational data.
- **Accuracy:** verify technical claims, dates, scope, cause and recovery time against a trusted source.
- **Confidentiality:** do not paste sensitive information into a public tool.
- **Least privilege:** give an agent only the access required for its task.
- **Human accountability:** a technician or service owner approves material actions and communications.
- **Fairness:** do not let an AI-generated assumption decide who receives support or whose report is believed.
- **Transparency:** record when AI assisted a draft if organisational policy requires it.
- **Safety:** do not allow an AI assistant to reset access, delete evidence, send an external message or change production systems without explicit, authorised controls.
- **Resilience:** keep a manual process for when the tool is unavailable or wrong.

### Which tickets can close?

The original fictional complaints were two sign-in failures and one failed record submission. All three officers can now sign in. The third officer still cannot submit the record.

The correct decision is to close the two resolved sign-in tickets only after the users confirm the original task. Keep the record-submission ticket open.

Useful message:

> “Thanks for checking. I will keep this ticket open because sign-in is working but Submit still fails. Please share the exact error text and time of the attempt. Do not send the visitor’s details. I will check the application owner’s status and update you by the agreed time.”

Service recovery is not the same as ticket closure. The person affected and the original business task still matter.

### Evidence an attendee should be able to produce

At the end of the session, an attendee should be able to produce a small, sanitised evidence set:

- one incident ticket that separates reported, observed, verified and unknown information;
- one escalation note that identifies business impact, risk and the next owner;
- one cybersecurity handover that avoids unsupported claims;
- one improved AI prompt with relevant, minimised context;
- one short review showing which AI claims are supported, contradicted or unverified;
- one personal learning plan naming the next skill and the evidence they will practise.

These outputs are not a separate workbook. They are the practical proof that the attendee can apply the ideas in this note.

## The support mindset

Technical knowledge gets you to a possible fix. Professional support combines:

- curiosity before assumptions;
- a method before random changes;
- evidence before conclusions;
- approval before sensitive action;
- empathy without false promises;
- documentation before handover;
- security in every ordinary task;
- human responsibility when AI is involved.

When the work is done well, the user receives more than a repaired device. The organisation gains a safer process, a clearer record and a technician who can be trusted with the next problem.

## Continue your training with FEMTECH

Register for **IT Support Operations and Systems Administration** at the **FITI front desk**, through the [FEMTECH Training website](https://femtechtraining.com/) for course information, or message **07059961675** with the course name.

**FEMTECH IT — Effective Tech Training for Career Development.**
