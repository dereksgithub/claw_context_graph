# Podcast-Intel: OpenClaw Skill — Scaffolding Prompt for Coding Agent

## Mission

Build an OpenClaw skill called `podcast-intel` that transforms passive podcast consumption into active knowledge capture. The skill transcribes, segments, summarizes, scores, and recommends podcast episodes — giving users a "worth your time" signal before they commit to listening, and a structured diary of what they've already consumed.

This is an open-source OpenClaw skill published to GitHub and ClawHub. It must follow OpenClaw's skill conventions exactly.

---

## Product Philosophy (Non-Negotiable Design Principles)

1. **Convert ambient absorption into directed learning.** Podcasts are high-value content consumed in a low-retention medium. The skill must capture structure and extract takeaways so the user retains what audio alone cannot provide.
2. **Hands-free by default.** The user should be able to say "brief me on podcasts" or have a cron trigger — no manual feed management beyond initial setup, in which the skills will ask the users to give their favourite podcast channels.
3. **Time-value scoring.** Every episode gets a score: how much novel, relevant information does it contain per minute? The user's scarcest resource is attention, not money.
4. **Cross-source deduplication.** If Huberman, Attia, and Rhonda Patrick all covered the same metabolic topic this week, surface the best treatment and flag the others as redundant.
5. **Consumption diary.** Every episode the user is briefed on gets logged to a local structured file. This is the seed of a personal knowledge graph. The diary is append-only, local-first, and human-readable.

---

## OpenClaw Skill Structure

```
~/.openclaw/workspace/skills/podcast-intel/
├── SKILL.md                    # Skill definition (OpenClaw reads this)
├── scripts/
│   ├── fetch_feeds.py          # RSS fetcher for podcast feeds  
│   ├── transcribe.py           # Audio → transcript (Whisper API or local)
│   ├── segment.py              # Split transcript into topical segments
│   ├── analyze.py              # LLM-powered: summarize, score, deduplicate
│   ├── recommend.py            # Generate ranked recommendations
│   ├── diary.py                # Append consumption log entry
│   └── utils/
│       ├── config.py           # Feed list + user interest config
│       ├── models.py           # Data classes for episodes, segments, scores
│       └── tts_output.py       # Optional: generate TTS-ready briefing text
├── config/
│   ├── feeds.example.yaml      # Example podcast feed list
│   └── interests.example.yaml  # Example user interest profile
├── references/
│   └── env-check.sh            # Environment variable discovery
├── requirements.txt            # Python dependencies
├── install.sh                  # One-shot setup script
└── README.md                   # User-facing documentation
```

---

## SKILL.md Content

Write the SKILL.md file with these specifications:

```yaml
---
name: podcast-intel
description: >
  Podcast intelligence engine. Transcribes, segments, summarizes, and scores
  podcast episodes from RSS feeds. Generates "worth your time" recommendations
  with cross-source deduplication and maintains a local consumption diary.
  
  Use this skill when the user asks about podcasts, wants podcast recommendations,
  says "what podcasts should I listen to", "podcast briefing", "what's worth
  listening to", "podcast summary", "summarize this podcast", "podcast diary",
  "what did I listen to", or any request involving podcast content analysis.
  
  Also activates for: "brief me on podcasts", "podcast recap", "new episodes",
  "what's new from [podcast name]", "is this episode worth it".
metadata:
  openclaw:
    emoji: "🎧"
    primaryEnv: "OPENAI_API_KEY"
    requires:
      bins: ["python3", "ffmpeg"]
      env:
        - OPENAI_API_KEY
      optionalEnv:
        - WHISPER_MODEL
        - PODCAST_INTEL_FEEDS
        - PODCAST_INTEL_INTERESTS
---
```

---

## Core Pipeline Architecture

The skill operates as a 5-stage pipeline. Each stage is a standalone Python script
that reads from stdin/files and writes structured JSON to stdout, so stages can be
run independently or composed.

### Stage 1: Fetch (`fetch_feeds.py`)

```
Input:  feeds.yaml (list of podcast RSS URLs)
Output: JSON array of new episodes with metadata

Logic:
- Parse each RSS feed using feedparser
- Extract: title, show_name, published_date, audio_url, duration, description
- Filter to episodes from last N hours (default: 168 = 7 days, configurable via --hours)
- Deduplicate by audio_url
- Output sorted by published_date descending

CLI:
  python3 scripts/fetch_feeds.py --config config/feeds.yaml --hours 168
  python3 scripts/fetch_feeds.py --feed-url "https://example.com/feed.xml" --hours 48

Output schema:
[
  {
    "id": "sha256(audio_url)[:12]",
    "show": "Huberman Lab",
    "title": "How to Optimize Your Sleep",
    "published": "2026-03-01T08:00:00Z",
    "audio_url": "https://...",
    "duration_seconds": 7200,
    "description": "...",
    "feed_url": "https://..."
  }
]
```

### Stage 2: Transcribe (`transcribe.py`)

```
Input:  Episode JSON (from Stage 1) or a single audio URL
Output: Timestamped transcript JSON

Logic:
- Download audio to temp file (use ffmpeg to convert to 16kHz mono WAV if needed)
- Transcribe using OpenAI Whisper API (default) or local whisper.cpp
- Output word-level or segment-level timestamps
- Clean up temp audio files after transcription
- Cache transcripts locally to avoid re-transcription

CLI:
  python3 scripts/transcribe.py --episode episode.json
  python3 scripts/transcribe.py --audio-url "https://..." --output transcript.json

Output schema:
{
  "episode_id": "abc123def456",
  "segments": [
    {
      "start": 0.0,
      "end": 45.2,
      "text": "Welcome to the Huberman Lab podcast..."
    }
  ],
  "full_text": "...",
  "word_count": 15420,
  "language": "en"
}

Configuration:
- WHISPER_MODEL env var (default: "whisper-1" for API, "base.en" for local)
- --local flag to use local whisper instead of API
- --cache-dir (default: ~/.openclaw/cache/podcast-intel/transcripts/)

Cost note in README:
- Whisper API: ~$0.006/minute → ~$0.72 for a 2-hour episode
- Local whisper: free but slower (base.en model ~real-time on M-series Mac)
```

### Stage 3: Segment (`segment.py`)

```
Input:  Transcript JSON (from Stage 2)
Output: Topical segments with boundaries and topic labels

Logic:
- Use a sliding window approach over transcript segments
- Detect topic boundaries using embedding similarity drops
  (when consecutive windows have cosine similarity < threshold, mark boundary)
- Alternative: use LLM to identify topic shifts (more accurate, higher cost)
- Label each segment with a topic summary (1-2 sentences)
- Estimate information density per segment (unique entities / duration)

CLI:
  python3 scripts/segment.py --transcript transcript.json
  python3 scripts/segment.py --transcript transcript.json --method llm

Output schema:
{
  "episode_id": "abc123def456",
  "topics": [
    {
      "topic_id": 0,
      "label": "Sleep architecture and circadian rhythm basics",
      "start_time": 0.0,
      "end_time": 1245.0,
      "duration_seconds": 1245,
      "key_entities": ["circadian rhythm", "melatonin", "adenosine"],
      "summary": "Huberman explains the two-process model of sleep regulation...",
      "information_density": 0.72
    }
  ],
  "total_topics": 8,
  "avg_topic_duration_seconds": 900
}
```

### Stage 4: Analyze & Score (`analyze.py`)

```
Input:  Segmented episodes (from Stage 3) + user interests config + consumption diary
Output: Scored episodes with per-segment relevance and novelty scores

Logic:
- Load user interests from config/interests.yaml
- Load consumption diary to check what topics user has already been exposed to
- For each episode's segments:
  a. Relevance score (0-1): how well does this segment match user interests?
  b. Novelty score (0-1): how much NEW information does this contain vs. what's
     already in the consumption diary? (high overlap with prior episodes = low novelty)
  c. Density score (0-1): information density from segmentation stage
- Episode-level "worth your time" score:
  WYT = weighted_avg(segment_scores) × (novel_segment_minutes / total_minutes)
- Cross-source deduplication:
  Compare topic embeddings across episodes from different shows.
  If two episodes cover the same topic (cosine > 0.85), flag the overlap
  and recommend the one with higher density + novelty.

CLI:
  python3 scripts/analyze.py --episodes segmented_episodes.json \
    --interests config/interests.yaml \
    --diary ~/.openclaw/workspace/podcast-intel/diary.jsonl

Output schema:
{
  "episode_id": "abc123def456",
  "show": "Huberman Lab",
  "title": "How to Optimize Your Sleep",
  "worth_your_time_score": 0.82,
  "novel_minutes": 48,
  "total_minutes": 120,
  "recommendation": "HIGH — 48 min of novel content on sleep optimization. 
    Segments 2 and 5 are most relevant to your interests. Skip segment 7 
    (overlaps with Attia episode from last week).",
  "segments_ranked": [
    {
      "topic_id": 2,
      "label": "Non-sleep deep rest (NSDR) protocols",
      "relevance": 0.91,
      "novelty": 0.88,
      "density": 0.75,
      "composite_score": 0.86,
      "listen_recommendation": "LISTEN — novel NSDR protocol not covered elsewhere"
    },
    {
      "topic_id": 7,
      "label": "Melatonin supplementation debate",
      "relevance": 0.70,
      "novelty": 0.15,
      "density": 0.60,
      "composite_score": 0.35,
      "listen_recommendation": "SKIP — covered more thoroughly in Attia #287"
    }
  ],
  "overlaps": [
    {
      "topic": "Melatonin supplementation",
      "this_episode_segment": 7,
      "overlaps_with": {
        "show": "Peter Attia Drive",
        "episode": "#287 — Sleep Masterclass",
        "segment": 3,
        "overlap_score": 0.91,
        "verdict": "Attia's treatment is more rigorous (cites 3 RCTs vs 1)"
      }
    }
  ]
}
```

### Stage 5: Diary (`diary.py`)

```
Input:  Analyzed episode(s) from Stage 4
Output: Appended entry to local JSONL consumption diary

Logic:
- Append a structured record for each episode the user has been briefed on
- Record: episode metadata, topics covered, scores, timestamp of briefing
- This file is the seed of the user's personal knowledge graph
- Format: JSONL (one JSON object per line, append-friendly)
- Also write a human-readable markdown summary to the OpenClaw memory directory

CLI:
  python3 scripts/diary.py --analysis analysis.json
  python3 scripts/diary.py --analysis analysis.json --diary-path custom/path/diary.jsonl

Diary JSONL schema (one line per episode):
{
  "briefed_at": "2026-03-05T07:30:00Z",
  "episode_id": "abc123def456",
  "show": "Huberman Lab",
  "title": "How to Optimize Your Sleep",
  "topics_exposed": ["sleep architecture", "NSDR protocols", "melatonin", ...],
  "topic_embeddings_hash": "sha256[:16] of concatenated topic embeddings",
  "wyt_score": 0.82,
  "novel_minutes": 48,
  "total_minutes": 120,
  "segments_recommended": [2, 5],
  "segments_skipped": [7],
  "overlap_flags": ["melatonin → Attia #287"]
}

Markdown diary entry (appended to memory/YYYY-MM-DD.md or a dedicated file):
## 🎧 Podcast Briefing — 2026-03-05

### Huberman Lab: How to Optimize Your Sleep (WYT: 82%)
- **Worth listening:** 48 min of 120 min total
- **Key topics:** NSDR protocols (novel), sleep architecture (review)
- **Skip:** Melatonin segment (covered better in Attia #287)
- **Top takeaway:** New NSDR protocol: 10-min yoga nidra at 3pm...
```

---

## Orchestration: Main Entry Point

Create a `main.py` that orchestrates the full pipeline:

```python
"""
podcast-intel main orchestrator.

Usage:
  python3 scripts/main.py                          # Full pipeline, all feeds, last 7 days
  python3 scripts/main.py --hours 48               # Last 48 hours only
  python3 scripts/main.py --show "Huberman Lab"    # Single show
  python3 scripts/main.py --episode-url "https://." # Analyze single episode
  python3 scripts/main.py --recommend-only          # Skip transcription, use cached
  python3 scripts/main.py --dry-run                 # Analyze but don't write diary
  python3 scripts/main.py --top N                   # Only output top N episodes
  python3 scripts/main.py --output json|markdown|tts # Output format
"""
```

The orchestrator should:
1. Fetch new episodes from all configured feeds
2. Check cache — skip transcription for already-transcribed episodes
3. Transcribe new episodes (this is the slow/expensive step)
4. Segment all transcripts
5. Analyze and score against user interests + diary history
6. Output ranked recommendations
7. Append to diary

For the SKILL.md tool definitions, expose these as separate tools the agent can call:

```
### podcast_briefing
Full pipeline: fetch, transcribe, segment, analyze, recommend, log.
python3 scripts/main.py --hours 168 --top 5 --output markdown

### podcast_analyze
Analyze a specific episode URL on demand.
python3 scripts/main.py --episode-url "URL" --output markdown

### podcast_diary
Show recent consumption diary entries.
python3 scripts/diary.py --show --last 7

### podcast_recommend  
Quick recommendations from cache (no new transcription).
python3 scripts/main.py --recommend-only --top 5 --output markdown
```

---

## Configuration Files

### feeds.example.yaml
```yaml
feeds:
  - name: "Huberman Lab"
    url: "https://feeds.megaphone.fm/hubermanlab"
    category: "health-science"
  - name: "Lex Fridman Podcast"
    url: "https://lexfridman.com/feed/podcast/"
    category: "tech-science"
  - name: "The Peter Attia Drive"
    url: "https://peterattiamd.com/feed/"
    category: "health-science"  
  - name: "Dwarkesh Podcast"
    url: "https://feeds.megaphone.fm/dwarkeshpatel"
    category: "tech-science"
  - name: "All-In Podcast"
    url: "https://feeds.megaphone.fm/allin"
    category: "business-tech"
  - name: "Acquired"
    url: "https://feeds.acquired.fm/acquired"
    category: "business"
```

### interests.example.yaml
```yaml
# User interest profile for relevance scoring
# Weights are 0.0-1.0 indicating how much you care about each topic area

interests:
  primary:  # High relevance weight (0.8-1.0)
    - "artificial intelligence and machine learning"
    - "neuroscience and brain optimization"
    - "startup strategy and fundraising"
  secondary:  # Medium relevance weight (0.5-0.7)
    - "health optimization and longevity"
    - "physics and mathematics"
    - "geopolitics and economics"
  casual:  # Lower relevance weight (0.2-0.4)
    - "philosophy and consciousness"
    - "history and biography"
    - "creative process and writing"

anti_interests:  # Negative weight — penalize these topics
  - "celebrity gossip"
  - "sports commentary"
  - "product advertisements"

# Custom keywords that always boost relevance
boost_keywords:
  - "spiking neural networks"
  - "EV charging"
  - "knowledge graphs"
  - "energy-based models"
```

---

## Dependencies (requirements.txt)

```
feedparser>=6.0
openai>=1.0
pydantic>=2.0
pyyaml>=6.0
numpy>=1.24
httpx>=0.27
```

Optional (for local processing):
```
# For local whisper transcription (not required if using API)
# openai-whisper>=20231117

# For local embedding-based segmentation
# sentence-transformers>=2.0
```

System dependencies: `ffmpeg` (for audio format conversion)

---

## Key Implementation Notes for the Coding Agent

1. **OpenClaw skill conventions:** 
   - All tools are defined in SKILL.md as bash commands calling Python scripts
   - Scripts stream JSON to stdout — the agent reads the output
   - Use `{baseDir}` placeholder in SKILL.md for the skill's directory path
   - Do NOT use web search or browser tools — this skill is self-contained
   - Follow the pattern from existing skills like `openclaw-feeds`

2. **LLM calls:** 
   - Use OpenAI-compatible API (works with DeepSeek, OpenRouter, etc.)
   - Read `OPENAI_API_KEY` and `OPENAI_BASE_URL` from environment
   - Use the cheapest model that works for each task:
     - Segmentation: gpt-4o-mini or equivalent
     - Summarization: gpt-4o-mini
     - Scoring/analysis: gpt-4o-mini (structured output)
   - Single LLM call per episode for summarization (batch all segments)
   - Estimate and log API cost per run

3. **Caching strategy:**
   - Cache dir: `~/.openclaw/cache/podcast-intel/`
   - Cache transcripts by episode_id (sha256 of audio_url)
   - Cache segmentations by transcript hash
   - Cache embeddings by segment text hash
   - Never re-transcribe a cached episode

4. **Error handling:**
   - If transcription fails (network, API), skip episode and continue
   - If a feed is unreachable, log warning and continue with others
   - If diary file doesn't exist, create it
   - Graceful degradation: if no interests config, use generic scoring

5. **Performance targets:**
   - Fetch all feeds: < 30 seconds
   - Transcribe one 2-hour episode: ~2-4 minutes (API), ~120 min (local base.en)
   - Segment + analyze: < 60 seconds per episode
   - Full pipeline for 10 new episodes (cached transcripts): < 5 minutes

6. **Privacy:**
   - All data stays local (transcripts, diary, cache)
   - No telemetry, no phone-home, no external API calls except for:
     - RSS feed fetching
     - Whisper API (if using cloud transcription)
     - LLM API (for summarization/scoring)
   - Diary JSONL is the user's data — never uploaded anywhere

7. **Output formatting:**
   - Default output is clean Markdown suitable for chat delivery
   - Support `--output json` for programmatic use
   - Support `--output tts` for a condensed script optimized for text-to-speech
   - TTS output should be <2 minutes of spoken content for the daily briefing

---

## Example User Interactions (for SKILL.md examples section)

```
User: "What podcasts should I listen to this week?"
→ podcast_briefing with --hours 168 --top 5

User: "Is the new Lex episode worth it?"
→ podcast_analyze with latest Lex Fridman episode URL

User: "Summarize the Huberman sleep episode"
→ podcast_analyze with specific episode

User: "What podcasts have I been listening to lately?"
→ podcast_diary --show --last 14

User: "Brief me on podcasts" (via morning cron)
→ podcast_briefing with --hours 24 --top 3 --output tts

User: "Set up a daily podcast briefing at 7am"
→ Help configure cron: 0 7 * * * python3 {skillDir}/scripts/main.py --hours 24 --top 3
```

---

## README.md Structure

1. One-line description + emoji
2. What it does (3 bullet points max)
3. Quick start (install + first run in <5 commands)
4. Configuration (feeds + interests)
5. Usage examples
6. How scoring works (brief, link to detailed doc)
7. Cost estimates (Whisper API + LLM per episode)
8. Architecture diagram (ASCII, pipeline stages)
9. Contributing
10. License: MIT

---

## Stretch Goals (Mark as TODO, Don't Implement in V1)

- [ ] Spotify API integration for episode discovery beyond RSS
- [ ] Speaker diarization (who said what)
- [ ] Clip extraction (output audio clips of high-scored segments)
- [ ] Integration with Plugin A (morning-curator) for unified briefing
- [ ] A2A endpoint: expose recommendations as an agent-queryable service
- [ ] Knowledge graph construction from diary data (this becomes the paid product)
- [ ] Multilingual podcast support
- [ ] YouTube video podcast support (extract audio from YT URLs)
