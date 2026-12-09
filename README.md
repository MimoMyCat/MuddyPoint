# MuddyPoint

**See exactly where your lecture lost the class.**

> **Note:** This README is temporary. It describes what we plan to build at DevHaven 3.0 (Open Innovation track). We will update it at the end of the hackathon to match what we actually built, with setup instructions and a demo guide.

## The problem

Professors find out a class is lost at the midsem, when it's too late to fix.

- **Silence in big lectures.** Few students ask questions in front of 100+ classmates. The most lost are often the least likely to ask.
- **Feedback comes too late.** End-of-semester course reviews can't fix this week's lecture.
- **Confusion compounds.** A student lost in week 3 is still lost at the midsem. The result is TA queues, cramming and weak midsems.

## What MuddyPoint does

1. **Show a QR.** The professor puts a QR code on the last slide. Students need no app and no login.
2. **Type one line.** Students answer anonymously: *"What was the muddiest point today?"*
3. **AI groups it.** The replies are grouped into a few confusion clusters, each linked to the lecture slide it's about.
4. **Fix it next class.** The professor sees, for example, "41% lost at Master theorem, slide 14", and approves a short explainer for students.

The idea builds on the "muddiest point" technique from teaching research (Mosteller, 1989; Angelo & Cross, 1993), made instant for large classes.

## Who it's for

| User | What they get |
|---|---|
| Professors (primary) | A ranked confusion map after every lecture, with no extra effort |
| Students | An anonymous voice, and explainers for exactly what confused them |
| TAs | Know before the lab which doubts are coming *(later)* |

## How the AI is used

AI that sorts, not a chatbot.

- **Embeddings + clustering:** groups similar replies, such as "didn't get case 2" and "master thm 2nd case??", into one cluster.
- **Cluster labels:** an LLM names each cluster and picks the most representative student quote.
- **Slide mapping:** semantic similarity, students' optional slide numbers and an LLM check link each cluster to its slide.
- **Explainers:** a short explanation per cluster, marked "AI-generated, review before sharing". Students see it only after the professor approves it.

## Safeguards

- Professors always see the raw replies.
- Students stay anonymous: no login and no personal data. One reply per device.
- A profanity filter masks offensive words.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React (Vite), Tailwind, Recharts, qrcode.react |
| Backend | FastAPI (Python) |
| Database | Supabase (Postgres + Realtime) |
| AI | Gemini API (embeddings + LLM), scikit-learn (clustering), PyMuPDF (slide text) |

The full build spec is in [`.plans/muddypoint-mvp-spec.md`](.plans/muddypoint-mvp-spec.md).

## Team CodeBlooded

Vivek (CSE) · Nuhad (CSAI) · Srijan (ECE) · Ojas (CSE)

## AI disclosure

- **In the product:** Gemini API, scikit-learn. MuddyPoint does not call the Claude API or any other Anthropic service.
- **Used before we learned that Claude Pro is not allowed at this hackathon:** Claude helped brainstorm and draft the pitch deck, and drafted this README and the build spec in `.plans/`.
- **During the build:** we use only free AI tools that the hackathon allows, and no Claude models. Every tool we use is logged in [`AI_USAGE.md`](AI_USAGE.md) and will be disclosed in the demo.
