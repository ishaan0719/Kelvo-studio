<div align="center">

# Kelvo Studio

**AI voice agents for Indian businesses, in the languages your customers actually speak.**

Hindi · Hinglish · English · Tamil · Marathi · Bengali · Telugu and more

<img src="assets/hero.jpg" alt="Kelvo Studio website: Your customers speak their language. Now your calls can too." width="100%">

</div>

Kelvo Studio designs, launches and tunes AI voice agents that call and answer customers in their own language. The agents run on proven voice platforms and plug into the tools a business already uses, so there are no engineers to hire and no telephony to manage.

---

## See a call in action

<img src="assets/demo-call.gif" alt="Animated demo: a Hinglish clinic call where the agent reschedules an appointment while the side panel fills in patient, reason, slot and booking status, then ticks off calendar, WhatsApp and CRM actions." width="100%">

The transcript runs on the left. On the right, the agent captures structured data as the customer speaks and, once the call ends, triggers the follow-up work: calendar updated, WhatsApp confirmation sent, CRM note logged.

> **Agent:** Namaste, main Sunrise Clinic ki AI assistant bol rahi hoon. Kya meri baat Rahul ji se ho rahi hai?
>
> **Customer:** Haan, bolo.
>
> **Agent:** Aapka kal ka 5 baje ka appointment Dr. Shah ke saath hai. Kya aap aa paayenge?
>
> **Customer:** Kal toh mushkil hai, kisi aur din ho sakta hai?
>
> **Agent:** Bilkul. Parson subah 11 baje ya shaam 6 baje slot khaali hai. Kaunsa theek rahega?

---

## How it works

<div align="center">
<img src="assets/hero-animation.gif" alt="Animated illustration: leads flow from a queue into the agent console, which dials, speaks in Hinglish, Hindi, English or Marathi, rings the customer's phone, and logs the result." width="80%">
</div>

Every call moves through four stages: **queue → dial → converse → log**.

```mermaid
flowchart TB
    subgraph Business["Your business"]
        CRM["CRM / sheet"]
        CAL["Calendar"]
        STORE["Store / orders"]
        LOAN["Loan book"]
    end

    subgraph Kelvo["Kelvo voice agent"]
        Q["Call queue<br/>and scheduling"]
        STT["Speech recognition<br/>Indian languages"]
        BRAIN["Conversation engine<br/>script, FAQs, guardrails"]
        TTS["Natural voice<br/>Hindi · Hinglish · English"]
        X["Outcome extraction"]
    end

    PHONE(("Customer's<br/>phone"))
    HUMAN["Your team<br/>(human handoff)"]

    subgraph Actions["After the call"]
        A1["Calendar updated"]
        A2["WhatsApp / SMS sent"]
        A3["CRM note logged"]
        A4["Payment link sent"]
    end

    CRM & CAL & STORE & LOAN --> Q
    Q -->|"registered Indian number"| PHONE
    PHONE <-->|"customer speaks"| STT
    STT --> BRAIN --> TTS -->|"agent replies"| PHONE
    BRAIN -.->|"needs a person"| HUMAN
    BRAIN --> X --> A1 & A2 & A3 & A4
```

### One call, step by step

```mermaid
sequenceDiagram
    autonumber
    participant B as Business system
    participant K as Kelvo agent
    participant C as Customer
    B->>K: New task (e.g. confirm tomorrow's appointment)
    K->>C: Calls from a registered number
    K->>C: "Namaste! Main Sunrise Clinic ki AI assistant hoon..."
    C->>K: "Kal mushkil hai, kisi aur din?"
    K->>C: Offers two open slots
    C->>K: "Shaam 6 baje."
    K->>C: Confirms and says goodbye
    K->>B: Slot moved, reason "reschedule", language "Hinglish"
    K->>C: WhatsApp confirmation
```

---

## What the agents do

<img src="assets/solutions.jpg" alt="Six sector cards: clinics and hospitals, lending and collections, e-commerce and D2C, education, real estate, and custom use cases." width="100%">

| Sector | Typical calls |
|---|---|
| **Clinics and hospitals** | Appointment booking, reminders, no-show recovery, post-visit follow-ups, feedback |
| **Lending and collections** | EMI reminders, promise-to-pay capture, soft collections, KYC follow-ups |
| **E-commerce and D2C** | COD confirmation, address verification, abandoned-cart recovery, delivery follow-ups |
| **Education** | Admission enquiries, demo-class and fee reminders, parent feedback |
| **Real estate** | Instant lead callback, site-visit scheduling, lead qualification |

The agents switch languages mid-call, handle interruptions and off-script questions, and hand off to a human when needed.

---

## From first call to live in about a week

<img src="assets/process.jpg" alt="Four steps: audit, build, pilot, tune." width="100%">

1. **Audit:** review the current call flow, scripts and recordings, and pick the highest-impact use case.
2. **Build:** configure the agent, knowledge base, languages and integrations.
3. **Pilot:** go live on a small batch of real calls, with a human fallback and call-by-call review.
4. **Tune:** refine prompts, pronunciation and flows every week, and report on outcomes, not just call counts.

---

## Know the savings before you start

<img src="assets/roi.jpg" alt="ROI calculator with sliders for call volume, call length, human and AI cost per minute, and share of calls handled, showing estimated monthly saving." width="100%">

The website's calculator estimates what automation saves from your own call volume, call length and costs.

## Try a real call

<img src="assets/live-call.jpg" alt="Form to request a live demo call: name, mobile number, language and scenario, with a consent checkbox." width="100%">

Visitors can ask a live demo agent to call them in Hinglish, Hindi or English, for clinic booking, payment reminder or COD confirmation scenarios.

<table>
<tr>
<td width="62%"><img src="assets/demo.jpg" alt="Completed demo call showing all captured fields and triggered actions."></td>
<td width="38%" align="center"><img src="assets/mobile.jpg" alt="Kelvo Studio website on a phone." width="85%"></td>
</tr>
<tr>
<td align="center"><sub>Completed call: every field captured, every action triggered</sub></td>
<td align="center"><sub>Built for phones too</sub></td>
</tr>
</table>

---

## Responsible by default

- Every agent says it is an AI at the start of the call.
- Registered calling numbers, with DND and consent rules respected.
- Agents never ask for OTPs, PINs, card or bank details.
- Calls are capped in length, and a human can always take over.

---

<div align="center">
<sub>This repository is a public overview of Kelvo Studio. The website and agent code are private.</sub>
</div>
