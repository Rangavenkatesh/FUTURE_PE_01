# AI Website Copy Generator for Local Businesses (`FUTURE_PE_01`)

**Internship Track:** Prompt Engineering — Future Interns (2026)  
**Task:** Task 1 — AI Website Copy Generator for Local Businesses  
**Repository:** [https://github.com/Rangavenkatesh/FUTURE_PE_01](https://github.com/Rangavenkatesh/FUTURE_PE_01)

---

## 1. Business Chosen
- **Business Name:** GlowCraft Unisex Salon & Studio
- **Category:** Local Salon & Grooming Studio
- **Location:** 100 Feet Road, Madhapur (near Durgam Cheruvu Metro & Hitech City), Hyderabad
- **Target Audience:** Busy IT professionals and college students in Madhapur and Hitech City
- **Business Problem Solved:** Most neighborhood salons rely on generic brochure copy (*"world-class beauty services"*) that fails to address customer pain points—such as Hyderabad's hard-water hair damage, strict hygiene concerns, waiting times, and aggressive retail upselling. This prompt system generates clear, benefit-driven, conversion-focused website copy tailored to local customer objections.

---

## 2. Prompt Engineering Logic
Rather than writing a one-off prompt, this project uses a **reusable, variable-driven prompt framework** designed to work across any local business:

1. **Role & Conversion Framing:** Assigns the AI the persona of a senior conversion copywriter focused on turning local visitors into booked appointments rather than writing generic descriptive text.
2. **Modular Input Variables:** Separates business-specific inputs (`[Business Name]`, `[Business Type]`, `[Location & Landmarks]`, `[Core Services]`, `[Key Differentiators]`, `[Tone Mode]`) from structural rules so the prompt can be reused for salons, cafes, clinics, coaching centers, or agencies.
3. **Conditional Tone Adaptation:** Built-in rules dynamically adjust the voice between **Friendly** (warm, conversational, energetic for salons and cafes) and **Professional** (reassuring, authoritative, jargon-free for clinics and agencies) while keeping sentences under 20 words and easy to scan.
4. **Negative Constraints:** Explicitly bans empty AI clichés (*"welcome to our website," "one-stop solution," "best-in-class," "look no further," "passionate team"*) to ensure authentic, publish-ready copy.
5. **Conversion Page Hierarchy:** Forces the output into three high-converting website sections:
   - **Homepage Copy:** Outcome-led H1, audience-specific sub-headline, dual CTAs, and a problem-solution intro.
   - **Services Page Content:** Benefit-driven service titles, *Ideal For* tags, 3 concrete deliverables per service, upfront ₹ pricing/duration, and proof-backed differentiators.
   - **Conversion CTA Sections:** A Google rating & satisfaction guarantee banner, a landmark/metro convenience block, and a peak-hour urgency booking prompt.

---

## 3. Tools Used
- **Google Gemini:** Prompt architecture design, tone testing, and website copy generation.
- **Lovable / Framer AI (Deployment-Ready Format):** Output structured in clean Markdown blocks ready for direct paste into no-code AI website builders.
- **GitHub:** Version-controlled documentation of prompts and client deliverables.

---

## 4. Repository Structure
```text
FUTURE_PE_01/
├── README.md                                  # Project overview, client context, and prompt logic
├── prompts/
│   ├── 01-website-copy-generator-prompt.md    # Reusable master prompt + pre-filled salon prompt
│   └── 02-web-developer-layout-prompt.md      # Frontend prompt to turn generated copy into a live webpage
└── outputs/
    └── glowcraft-salon-website-copy.md        # Complete publish-ready copy (Homepage, Services, CTAs)
