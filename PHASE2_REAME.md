# Melody Medicine – Phase 2 Integration Guide
## For: retro-remembrance-rhythm (Vite + React + TypeScript + Supabase)

---

## Files to add to the project

| File | Where to put it |
|---|---|
| `melodyEngine.ts` | `src/lib/melodyEngine.ts` |
| `melodyQuestions.ts` | `src/lib/melodyQuestions.ts` |
| `useMelodyEngine.ts` | `src/hooks/useMelodyEngine.ts` |

That's it. No existing files need to be deleted.

---

## Step 1 — Copy the three files in

```bash
# From the project root
cp melodyEngine.ts src/lib/melodyEngine.ts
cp melodyQuestions.ts src/lib/melodyQuestions.ts
cp useMelodyEngine.ts src/hooks/useMelodyEngine.ts
```

---

## Step 2 — Upgrade useTimeOfDayPlaylists.ts

Open `src/hooks/useTimeOfDayPlaylists.ts`.

Find the `initializeUserPlaylists` function. It currently builds a search query like this:

```ts
const searchQuery = `${cherished_era} ${musicPreference} ${location} hits`;
```

**Replace that block** with:

```ts
import { useMelodyEngine } from '@/hooks/useMelodyEngine';
import { getTimeSlot } from '@/lib/melodyEngine';

// Inside initializeUserPlaylists, replace the query-building block:
const melodyQueries = melodyEngine.getSearchQueries(getTimeSlot());
const searchQuery = melodyQueries[0]; // primary query
```

Or if you want to pass all queries to the Spotify search:
```ts
const melodyQueries = melodyEngine.getSearchQueries(getTimeSlot());
// Use melodyQueries array instead of the single searchQuery string
```

---

## Step 3 — Upgrade useSpotify.ts generatePlaylist()

Open `src/hooks/useSpotify.ts`.

Find the `searchQueries` array inside `generatePlaylist()`. It currently looks like:

```ts
const searchQueries = [];
if (cherished_era) {
  searchQueries.push(`${cherished_era} hits`, ...);
}
// ... many more push() calls
```

**Replace the entire searchQueries building block** with:

```ts
import { buildSearchQueries, mapOnboardingToAssessment, getTimeSlot } from '@/lib/melodyEngine';

// At the start of generatePlaylist(), after you have the preferences object:
const assessment = mapOnboardingToAssessment(
  Object.entries(preferences || {}).map(([question_label, answer_text]) => ({
    question_label,
    answer_text: String(answer_text),
  }))
);

const searchQueries = buildSearchQueries(assessment, getTimeSlot());
```

This replaces ~80 lines of keyword string building with the Phase 2 engine.
The rest of the function (parallel search, track selection, Supabase storage) stays identical.

---

## Step 4 — Upgrade AssessmentQuestionnaire.tsx

Open `src/components/assessment/AssessmentQuestionnaire.tsx`.

Import the new question definitions:

```ts
import { MELODY_QUESTIONS } from '@/lib/melodyQuestions';
```

The `MELODY_QUESTIONS` array contains all 14 MELODY MEDICINE questions with:
- `id` — maps to the existing `question_label` column in `onboarding_responses`
- `title` — question text
- `helperText` — shown below the question
- `type` — `'single' | 'multi' | 'text' | 'dropdown'`
- `options` — array of `{ value, label }` pairs

Replace or extend the existing questions array with `MELODY_QUESTIONS`.
The `id` fields are designed to match the existing Supabase column names
so no database migration is needed.

---

## Step 5 — Add completeness indicator (optional but recommended)

In any component that shows the assessment status:

```tsx
import { useMelodyEngine } from '@/hooks/useMelodyEngine';

const { completenessScore, isReady } = useMelodyEngine();

// Show a progress bar
<div className="w-full bg-gray-200 rounded-full h-2">
  <div
    className="bg-green-500 h-2 rounded-full transition-all"
    style={{ width: `${completenessScore}%` }}
  />
</div>
<p>{completenessScore}% personalised</p>
```

---

## Step 6 — Test the engine directly

Add this temporary test anywhere (e.g. in Dashboard.tsx):

```tsx
import { useMelodyEngine } from '@/hooks/useMelodyEngine';

const { currentParams, assessment, isReady, completenessScore } = useMelodyEngine();

console.log('Assessment:', assessment);
console.log('Completeness:', completenessScore + '%');
console.log('Current params:', currentParams);
console.log('Slot:', currentParams?.meta.slot);
console.log('Sundowning mode:', currentParams?.meta.flags.sundowingMode);
console.log('Genres:', currentParams?.meta.genresUsed);
```

---

## What changes in the user experience

| Before Phase 2 | After Phase 2 |
|---|---|
| Search query: `"1970s hits therapeutic"` | Search query: `genre:"soul" year:1963-1973` |
| Same energy level all day | Energy drops automatically in the evening |
| No sundowning awareness | Evening playlist hard-capped for agitation/sundowning |
| No reaction weighting | "Taps feet" → higher danceability and tempo |
| No outcome targeting | "Calm them down" → lower energy, higher acousticness |
| Morning same as night | Morning: 0.45 energy, 95 BPM — Night: 0.15 energy, 62 BPM |

---

## Phase 3 — What to build next

The `meta` object returned with every playlist is the foundation for Phase 3:

```ts
{
  slot: 'evening',
  profile: 'calming & sundowning prevention',
  peakEra: '1960s',
  audioFeatures: { valence, energy, tempo, acousticness, danceability },
  flags: { sundowingMode: true, ... }
}
```

**Phase 3 will:**
1. Log what was played, skipped, and repeated (behaviour tracking)
2. Store caregiver feedback per session ("this worked well tonight")
3. Use that data to adjust the audio feature weights per individual
4. Move from profile-based playlists → individually-learned playlists

The key Supabase tables to add in Phase 3:
- `playlist_sessions` — one row per generation (with meta JSON)
- `track_events` — played / skipped / repeated per track
- `caregiver_feedback` — session rating + notes

Store the `meta` object from Phase 2 in `playlist_sessions` now
so Phase 3 has historical data to learn from from day one.

---

## Environment variables (no changes needed)

Phase 2 uses the same environment variables as Phase 1:
```
VITE_SPOTIFY_CLIENT_ID=
VITE_SPOTIFY_CLIENT_SECRET=
VITE_SPOTIFY_REDIRECT_URI=
SPOTIFY_CLIENT_ID=
SPOTIFY_CLIENT_SECRET=
```

No new environment variables required.

---

*Melody Medicine Phase 2 — built for real dementia care situations.*
*Contact: olohuobam@gmail.com*
