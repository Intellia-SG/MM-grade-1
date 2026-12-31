# Mental Math Strategies (Grade 1)

An interactive React + Vite learning module that teaches Grade 1 mental math addition strategies through guided stories, interactive simulations, narrated practice questions, and reflection.

## Learning Phases

1. **Intro** — Welcome screen with audio toggle.
2. **Wonder** — Hook question introducing the **Make a 20** strategy (`19 + 6`).
3. **Story** — Illustrated, narrated stories covering Doubles, Near Doubles, Make a Ten, and Counting On.
4. **Simulate** — 8 interactive strategy stations (2 rounds each):
   - Doubles Mirror
   - Near Doubles Machine
   - Make a Ten
   - Counting On Jump
   - Zero Power
   - Switcheroo
   - Fast Tens Builder
   - Make a Twenty
5. **Practice** — 30 narrated multiple-choice questions with dynamically shuffled options.
6. **Reflect** — Final score summary and option to replay.

## Getting Started

```bash
npm install
npm run dev
```

### Available Scripts

- `npm run dev` — Start the Vite development server
- `npm run build` — Build the production bundle into `dist/`
- `npm run preview` — Preview the production build locally
- `npm run lint` — Run ESLint

## Audio Generation (Optional)

Pre-generated narration audio files live in `public/audio/`. You only need an API key if you want to regenerate them.

1. Create a `.env.local` file in the project root (already ignored by `.gitignore`):
   ```env
   ELEVENLABS_API_KEY=your_elevenlabs_api_key
   ```
   Do **not** use the `VITE_` prefix — the key is only used by local generation scripts, never in frontend code.
2. Run the desired Node script, for example:
   ```bash
   node scripts/generate_audio.cjs
   ```
   Other audio scripts in `scripts/`:
   - `scripts/generate_story_audio.cjs`
   - `scripts/generate_updated_audio.cjs`
   - `scripts/generate_wonder_audio.cjs`

## Project Structure

- `src/App.jsx` — Phase navigation, progress bar, and audio toggle
- `src/components/` — `IntroScreen`, `WonderPhase`, `StoryPhase`, `SimulatePhase`, `PracticePhase`, `ReflectPhase`, `FloatingNumbers`
- `src/utils/audio.js` — Audio playback helper for files under `public/audio/`
- `public/audio/` — Pre-generated MP3 narration clips
- `public/images/` — Story phase illustrations
- `scripts/` — Local ElevenLabs audio generation scripts
- `vercel.json` — SPA deployment configuration for Vercel
