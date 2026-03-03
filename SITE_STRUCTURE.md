## Monash Water Polo Club – Site Structure (Draft 2026)

This document captures the agreed **information architecture and content structure** for the redesigned Monash University Water Polo Club website.  
It is stack-agnostic but written with a future Next.js implementation in mind.

Core principles:

- **Fun and welcoming**: social, friendly, low-pressure, all abilities.
- **Not just a uni club**: open to **Monash students, juniors, and local adults**.
- **Victoria’s largest water polo club**: in terms of members, with a **big junior program and large alumni community**.
- **Free to try**: first trainings are free to attend before committing to registration and fees.

---

## 1. Top-Level Navigation (Pages)

- `Home`
- `About`
- `Join Us`
- `Training Times`
- `Club Fees & Registration`
- `Members Hub`
- `Coaches`
- `Competitions`
- `Committee & Governance`
- `News & Newsletters`
- `Store` (informational only, no online checkout)
- `Contact Us`

Social links (Instagram, Facebook) appear in:

- Header (icons, always visible)
- Footer (icons + text links)

---

## 2. Page-by-Page Structure (Text-Only Outlines)

### 2.1 Home – “Welcome & Pathways”

**Purpose:** Fast, friendly overview; direct new people to the right path; highlight that the club serves students, juniors, and adults, and is Victoria’s largest water polo club.

**Sections:**

1. **Hero: Welcome to Monash Water Polo**
   - One-liner about being a fun, welcoming club for Monash students, juniors, and local adults.
   - Tagline: “We’re Victoria’s largest water polo club, with active junior and adult programs and a huge community of alumni.”
   - CTAs: “Join Us” (primary), “I’m New to Water Polo” (secondary).
   - Subtext: “Your first trainings with us are free to try.”

2. **Why People Love This Club**
   - 3–4 bullet points, e.g.:
     - Open to students, alumni, local community, and juniors.
     - Fun, social culture with plenty of events.
     - Coaches who love teaching beginners.
     - Pathways for both social and competitive players.

3. **Ways to Get Involved**
   - Three cards linking to `Join Us`:
     - “New to Water Polo”
     - “Experienced Player”
     - “Juniors & Parents”

4. **What’s On Right Now**
   - 3 highlight cards (pulled from Members Hub / News), e.g.:
     - Current season highlight.
     - Next social event.
     - Next try/come-and-try session.

5. **Our Community in Photos**
   - Curated gallery with short captions emphasising:
     - Mix of students, juniors, and adults.
     - Fun and inclusive vibe.

6. **Footer CTA**
   - Short line: “Still unsure? Come to a free training and say hi.”
   - Link to `Join Us` or `Training Times`.

---

### 2.2 About – “Our Story & Identity”

**Purpose:** Tell the club’s story, identity, and values; make clear it’s not just a uni-only club.

**Sections:**

1. **Who We Are**
   - Intro paragraph:
     - Based at Monash Clayton.
     - Open to Monash students, juniors, and local adults.
     - “We’re Victoria’s largest water polo club with a huge alumni community.”
   - Emphasis on fun, learning, and community.

2. **Our History**
   - Timeline-style highlights:
     - Founding year.
     - Growth in senior and junior programs.
     - UniSport Nationals participation.
     - Key milestones (e.g. first juniors program, major tournament hosting).

3. **Our Values**
   - 3–5 values with one line each, e.g.:
     - Fun
     - Inclusion
     - Development
     - Respect
     - Community
   - Mention that beginners are welcome and that it’s free to try training first.

4. **Where We Play**
   - Description of the Doug Ellis pool and facilities.
   - Location context (Monash University Clayton campus).
   - Link to map / directions.

---

### 2.3 Join Us – “Choose Your Path”

**Purpose:** Provide clear, low-friction pathways into the club for different audiences (new, experienced, juniors, adults).

**Sections:**

1. **Hero: Ready to Jump In?**
   - Text: “Whether you’re a Monash student, a parent with juniors, or an adult looking for a new sport, there’s a place for you here.”
   - CTA: “Register Your Interest” (future form).
   - Note: “Your first trainings with us are free.”

2. **New to Water Polo**
   - What to expect at a first session (vibe, drills, games).
   - Minimum swimming comfort.
   - Reassure: coaches expect beginners and love teaching.
   - Explicit: you can attend some trainings for free before deciding.

3. **Experienced Player**
   - How team placement works:
     - Chat with coaches.
     - Attend a trial training.
     - Grading if needed.
   - Link out to `Competitions` and `Training Times`.

4. **Juniors & Parents**
   - Age groups and pathways for juniors.
   - Focus on fun, safety, and skill development.
   - Mention child-safety and coaching standards.
   - Note the free trial period for juniors as well.

5. **How to Get Started (3 Steps)**
   - 1) Reach out via interest form or email.
   - 2) Come to a **free training session** (link to `Training Times`).
   - 3) Join a team and complete registration (link to `Club Fees & Registration`).

---

### 2.4 Training Times – “Clear Grid by Group”

**Purpose:** Show training schedule clearly for seniors/adults and juniors; help people choose the right session.

**Sections:**

1. **Hero: When We Train**
   - Short, friendly intro: flexible training options for students, juniors, and adults.

2. **Senior & Adult Training Schedule**
   - Table grouped by day/time/location.
   - Columns could be: Day, Time, Group/Level, Notes.
   - Notes highlight:
     - Good first session for beginners.
     - More advanced/performance sessions.

3. **Junior Training Schedule**
   - Table by age group (e.g. U12, U14, U16, U18).
   - Day/time/location and any notes (e.g. “parents welcome to watch from stands”).

4. **How to Pick a Session**
   - 3–5 practical bullet points summarising:
     - Suggested starting sessions for new adults.
     - Suggested starting sessions for juniors.
   - Reminder that **initial trainings are free to try** before committing.

---

### 2.5 Club Fees & Registration – “Simple Breakdown”

**Purpose:** Make costs clear and fair; explain what’s included; guide people through registration.

**Sections:**

1. **Hero: How Fees Work**
   - Why fees exist (pool hire, coaching, equipment, admin).
   - Emphasise transparency and value.
   - Clarify: training is free to try first; fees start once you’re ready to register.

2. **Fees at a Glance**
   - Table with rows for categories such as:
     - Senior Player
     - Junior Player
     - Social Player
     - Nationals-only (if applicable)
   - Columns:
     - Club Fee
     - Match Fee
     - Registration Fee
     - Season coverage (e.g. July–December)

3. **What’s Included**
   - Bulleted list explaining:
     - Coaching.
     - Pool hire.
     - Equipment and balls.
     - Admin and club running costs.
     - Support for social events if relevant.

4. **How to Register**
   - Step-by-step for the registration process:
     - Sign up with the club / Monash portal.
     - Register with Water Polo Victoria / Revolutionise.
     - Confirm payment of club and match fees.
   - Links to external registration platforms.

5. **Financial Support**
   - Statement that payment plans or hardship support are available.
   - Contact details (e.g. Treasurer / Secretary email).

---

### 2.6 Members Hub – “Everything in One Place”

**Purpose:** Single hub for current members (students, juniors, adults) to find fixtures, trainings, events, and key notices.

**Sections:**

1. **Welcome Back, Members**
   - Short seasonal greeting.
   - Acknowledge mix of students, juniors, parents, and adult players.

2. **This Week at a Glance**
   - Compact list or calendar of all trainings and key games this week.
   - Distinguish juniors vs seniors/adults where relevant.

3. **Upcoming Fixtures**
   - Group by team:
     - Men’s teams.
     - Women’s teams.
     - Mixed/social teams.
     - Junior teams.
   - Links to external fixtures (e.g. Revolutionise) per team.

4. **Upcoming Events**
   - Cards or list for upcoming:
     - Social events.
     - Junior BBQs / family events.
     - Information nights.
     - Fundraisers.

5. **Important Notices**
   - Panel for:
     - Last-minute changes (pool closures, training time changes).
     - Key governance notices (AGM date, policy changes).

---

### 2.7 Coaches – “Meet the Coaches”

**Purpose:** Humanise the coaching team, reassure beginners and parents, and show the club’s development focus.

**Sections:**

1. **Why Coaches Matter Here**
   - Short text about supportive, development-focused coaching.
   - Emphasise that coaches work with complete beginners, juniors, and adults.

2. **Coaching Team Profiles**
   - Cards for each coach, containing:
     - Photo.
     - Name.
     - Role (e.g. Head Coach, Junior Lead, Senior Women’s Coach).
     - Short, fun bio (playing/coaching background).
     - One-line coaching philosophy (e.g. “fun first, improvement always”).

3. **How Coaching Works**
   - Outline coaching structure:
     - Overall head coach / coaching coordinator.
     - Senior program coaches.
     - Junior program coaches.
   - Reassurance for new players and parents.

---

### 2.8 Competitions – “Where We Compete”

**Purpose:** Explain the competition landscape and how members—from juniors to adults—get into teams and play.

**Sections:**

1. **Domestic Leagues**
   - Overview of Victorian state leagues.
   - Which men’s/women’s/mixed teams the club runs.
   - Typical season timing and game nights.

2. **Juniors Competitions**
   - Age-band competitions and leagues.
   - Typical season structure.
   - Emphasis on fun and development for juniors.

3. **UniSport Nationals**
   - What UniSport Nationals are.
   - How Monash teams participate.
   - How students can aim to make Nationals teams.

4. **Tournaments We Host or Attend**
   - e.g. Ballarat Junior Water Polo Tournament.
   - Any other recurring tournaments.

5. **How You Get Into a Team**
   - Short explanation:
     - Train with the club.
     - Talk to coaches.
     - Get placed into an appropriate team.
   - Link back to `Join Us` and `Training Times`.

---

### 2.9 Committee & Governance – “Who Runs the Club”

**Purpose:** Make governance transparent, honour volunteers and life members, and centralise rules and minutes.

**Sections:**

1. **Current Committee (Year)**
   - Grid of current committee members:
     - Name.
     - Role.
     - Contact email (role-based where possible).
   - Note that the committee represents juniors, adults, and student members.

2. **Previous Committees**
   - Archive by year:
     - Each year expands to show list of names and roles.
   - Enables a long-term historical view.

3. **Life Members**
   - Honour roll:
     - Name.
     - Short description of contributions.

4. **Club Rules & Policies**
   - Short summary of expectations:
     - Fun, respect, inclusion, safety.
   - Links to PDFs / documents:
     - Constitution.
     - Code of Conduct.
     - Child Safety / Member Protection.
     - Social media policy.
     - Any other key policies.

5. **AGM Outcomes & Meeting Minutes**
   - List/accordion of meetings:
     - AGMs by year (with key outcomes and link to minutes).
     - Optionally, key committee meetings by date (with links to minutes).

---

### 2.10 News & Newsletters – “Club Newsroom”

**Purpose:** Central place for updates, stories, and newsletter archives.

**Sections:**

1. **Latest News**
   - Chronological list of recent posts:
     - Title.
     - Date.
     - Short teaser/summary.
   - Mix of club updates, juniors/adults highlights, and governance announcements.

2. **Newsletters Archive**
   - Group newsletter issues by year.
   - Each entry includes:
     - Title.
     - Date.
     - Short description.
     - Link to full newsletter (web page and/or PDF).

3. **Filters / Tags**
   - Simple tagging system, e.g.:
     - Club News.
     - Juniors.
     - Adults & Seniors.
     - Governance.

---

### 2.11 Store – “Club Gear & How to Purchase”

**Purpose:** Informational page for merchandise; actual purchases handled offline or via external systems if needed.

**Sections:**

1. **Club Gear**
   - List of items (e.g. bathers, caps, hoodies).
   - Images and short descriptions.

2. **How to Order**
   - Explanation of current ordering process:
     - Who to contact.
     - When orders are placed.
     - How payment is handled (no online checkout required).

3. **Sizing & FAQs**
   - Notes on sizing and typical lead times.

---

### 2.12 Contact Us – “Easy Contact Options”

**Purpose:** Make it simple for any audience—students, parents, local adults, sponsors—to get in touch.

**Sections:**

1. **How to Reach Us**
   - Friendly intro:
     - Encourage questions from new players and parents.

2. **Contact Form**
   - Fields:
     - Name.
     - Email.
     - “I’m interested in” (New player – adult, New player – junior, Current member, Sponsorship, Other).
     - Message.

3. **Direct Contacts**
   - Role-based email addresses, e.g.:
     - info@monashuniwaterpolo.com.au
     - juniors@monashuniwaterpolo.com.au
     - sponsorship@monashuniwaterpolo.com.au

4. **Social Links**
   - Instagram and Facebook links/icons.
   - One line describing what gets posted (photos, updates, events).

5. **Venue & Map**
   - Doug Ellis Swimming Pool address.
   - Link to map / directions.

---

## 3. Notes for Future Implementation (Next.js-Friendly)

- Use a **layout component** for global header and footer (including primary navigation and social icons).
- Model recurring content as data collections (e.g. committees, meetings, news, newsletters, training sessions, fees) so annual updates do not require code changes.
- Keep this file updated as the committee refines wording or adds/removes sections.

