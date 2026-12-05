# The AI Learning Companion — Teach, Don't Tell

An AI-powered Socratic tutor built with **Next.js (App Router)**, **TypeScript**, **Tailwind CSS**, and the **Google Gemini API** (`@google/generative-ai`). The companion guides learners step-by-step through a Binary Search boundary-tracing problem rather than immediately giving away the solution.

---

## Features & Architecture

- **Fixed Concept Card & Permanently Visible Practice Problem (`src/lib/concept-card.ts`, `src/components/PracticeProblemPanel.tsx`)**:
  - Displays the Binary Search algorithm rules, complexity notes ($O(\log n)$ time, $O(1)$ iterative auxiliary space), sorted array `[3, 8, 12, 17, 23, 31, 38, 42, 56]` with index badges `0`–`8`, target `31`, and all 5 required explanation points.
- **Server-Side Gemini Integration (`src/lib/gemini.ts`, `src/app/api/tutor/route.ts`)**:
  - Uses `gemini-2.5-flash` (overridable via `GEMINI_MODEL`) strictly on the server via `POST /api/tutor`.
  - Enforces a structured JSON response schema (`responseMimeType: "application/json"`, `responseSchema`) for evaluation, action selection, misconception tagging, tutor response, and end-of-run Understanding Summary.
- **Deterministic State Machine Enforcement (`src/lib/state-machine.ts`)**:
  - **Max 3 Learner Turns per Run:** Every submission (including empty messages, off-topic/injection attempts, and Show Solution) consumes 1 turn. Inputs are rejected once Turn 3 concludes or the Understanding Summary triggers.
  - **Max 2 Progressive Hints:** Hint 1 guides the learner to `mid = 4` (`array[4] = 23`) and its comparison with `31`; Hint 2 narrows the remaining range (`low = 5`, `high = 8`, `mid = 6`) without revealing the final answer.
  - **Max 1 Neutral Clarifying Question (Turn 1 Only):** Allowed only on Turn 1 when essential trace details are missing/ambiguous, without giving clues. Using a Turn 1 clarification automatically caps total hints for the rest of the run to **1 (`Hint 1` only)** on Turn 2.
  - **Turn 3 Reveal & Understanding Summary (`src/components/UnderstandingSummaryCard.tsx`):** Assigns strictly one of `Demonstrated Understanding`, `Developing`, or `Getting Started`, paired with an evidence-based explanation, one personalized next-step recommendation, and a **Start New Run** reset button.
- **Graceful AI Fallback**:
  - If `GEMINI_API_KEY` is missing, rate-limited (HTTP 429), times out, or returns an unexpected error, `/api/tutor` falls back cleanly to a deterministic Concept Card evaluator (`buildFallbackDecision`), preserves all state machine guarantees, and clearly badges the response as Fallback Mode.

---

## Prompt Design & Server-Side Validation

1. **System Prompt Grounding**: `buildSystemPrompt` embeds the exact Concept Card rules, the 5-point Reference Solution rubric, and the current deterministic counters (`currentTurn`, `hintsGivenSoFar`, `clarificationUsed`).
2. **Server-Side Clamping**: `validateAndClampTutorTurn` never trusts raw LLM output blindly:
   - `hasCompleteSolutionEvidence` guards against false `"correct"` evaluations when key trace milestones (`0`/`8`, `4`/`23`, `6`/`38`, `5`/`31`, `3` inspections) are missing.
   - `action_taken` is clamped by turn and hint budget (e.g., Turn 2 cannot ask a clarifying question; Turn 1 clarification prevents `hint_2`; Turn 3 non-correct always forces `reveal_solution`).
   - `understanding_summary.label` is deterministically computed from `hintCount` and completion path (`Demonstrated Understanding` if `hintCount === 0`, `Developing` if `hintCount >= 1`, `Getting Started` if solution revealed).

---

## Security Measures

- **API Key Isolation**: `GEMINI_API_KEY` is read exclusively from `process.env.GEMINI_API_KEY` inside `src/lib/gemini.ts` (never imported in client components, no `NEXT_PUBLIC_` prefix).
- **Prompt-Injection & Off-Topic Guardrails**: `detectSpecialInput` intercepts common prompt-injection attempts and empty submissions before calling Gemini, returning a polite redirect while consuming 1 turn and never leaking system prompts or environment variables.
- **Input & State Validation**: `/api/tutor` validates state counter bounds (`0 <= turnCount <= 3`, `0 <= hintCount <= 2`, `!isCompleted`) and returns HTTP `400` if a completed run attempts additional turns.

---

## Setup & Local Development

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment variables
Copy `.env.example` to `.env.local` and add your free-tier Google Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey):
```bash
cp .env.example .env.local
```
Edit `.env.local`:
```env
GEMINI_API_KEY=your_gemini_api_key_here
# Optional:
# GEMINI_MODEL=gemini-2.5-flash
```

### 3. Run the development server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Running Tests & Quality Checks

The automated Vitest suite (`tests/tutor.test.ts`) covers all 6 evaluation scenarios:
1. Correct on Turn 1 (plus Turn 1 neutral clarification without penalty)
2. Incorrect/partial → Hint 1 → Correct (plus Turn 1 clarification capping hints to Hint 1)
3. Incorrect/partial through Turn 3 → Worked solution reveal & Turn 4 block
4. Explicit Show Solution button & text request
5. Empty & off-topic input redirects
6. Prompt-injection resistance & Gemini rate-limit fallback

Run the suite:
```bash
npm test
npm run typecheck
npm run lint
npm run build
```

---

## Deployment (Vercel)

1. Push the repository to GitHub/GitLab/Bitbucket or deploy via the Vercel CLI.
2. Add `GEMINI_API_KEY` in **Project Settings → Environment Variables** on Vercel.
3. Deploy — Next.js App Router automatically serves `POST /api/tutor` as a server-side serverless function.

---

## Known Limitations

- **Single Practice Problem Scope**: The Concept Card and reference trace are intentionally fixed to Binary Search on `[3, 8, 12, 17, 23, 31, 38, 42, 56]` with target `31`.
- **Client-Held Run State**: Run counters and chat history are stored in React client state and passed per turn; while server-side validation clamps transitions and rejects completed runs, a production multi-user deployment could persist sessions in a database or signed session cookie.
- **Heuristic Completeness Guard**: `hasCompleteSolutionEvidence` uses token verification for required numeric milestones alongside Gemini's semantic grading; unconventional phrasing without numeric values (`4, 23, 6, 38, 5, 31, 3`) is treated as partial so learners explicitly state all 5 rubric items.
