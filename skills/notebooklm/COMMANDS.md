# NotebookLM Command Reference

**Set NLM path (detect OS):**
```bash
if [[ "$OSTYPE" == "msys" || "$OSTYPE" == "cygwin" || -n "$WINDIR" ]]; then
  NLM=~/.notebooklm-venv/Scripts/notebooklm
  export PYTHONIOENCODING=utf-8 PYTHONUTF8=1
else
  NLM=~/.notebooklm-venv/bin/notebooklm
fi
```

## Core Commands

| Task | Command |
|------|---------|
| List notebooks | `$NLM list` |
| Create | `$NLM create "Title"` |
| Set context | `$NLM use <id>` |
| Status | `$NLM status` |
| Check auth | `$NLM auth check` |
| Add URL | `$NLM source add "https://..."` |
| Add file | `$NLM source add ./file.pdf` |
| Add YouTube | `$NLM source add "https://youtube.com/..."` |
| List sources | `$NLM source list` |
| Wait source | `$NLM source wait <id>` |
| Source text | `$NLM source fulltext <id>` |
| Web research | `$NLM source add-research "query"` |
| Deep research | `$NLM source add-research "query" --mode deep --no-wait` |
| Research status | `$NLM research status` |
| Chat | `$NLM ask "question"` |
| Chat + refs | `$NLM ask "question" --json` |
| History | `$NLM history` |
| Artifact list | `$NLM artifact list` |
| Wait artifact | `$NLM artifact wait <id> --timeout 2700  # 45 min max` |

## Generate Commands

All support: `-s <source_id>`, `--language`, `--json`, `--retry N`

| Type | Command | Key Options |
|------|---------|-------------|
| Podcast | `$NLM generate audio "instructions"` | `--format [deep-dive\|brief\|critique\|debate]` `--length [short\|default\|long]` |
| Video | `$NLM generate video "instructions"` | `--format [explainer\|brief]` `--style [auto\|classic\|whiteboard\|kawaii\|anime\|watercolor\|retro-print\|heritage\|paper-craft]` |
| Slides | `$NLM generate slide-deck` | `--format [detailed\|presenter]` `--length [default\|short]` |
| Slide revision | `$NLM generate revise-slide "prompt" --artifact <id> --slide N` | `--wait` |
| Infographic | `$NLM generate infographic` | `--orientation [landscape\|portrait\|square]` `--detail [concise\|standard\|detailed]` |
| Report | `$NLM generate report` | `--format [briefing-doc\|study-guide\|blog-post\|custom]` |
| Mind map | `$NLM generate mind-map` | *(sync, instant)* |
| Data table | `$NLM generate data-table "description"` | description required |
| Quiz | `$NLM generate quiz` | `--difficulty [easy\|medium\|hard]` `--quantity [fewer\|standard\|more]` |
| Flashcards | `$NLM generate flashcards` | `--difficulty [easy\|medium\|hard]` `--quantity [fewer\|standard\|more]` |

## Download Commands

| Type | Command |
|------|---------|
| Audio | `$NLM download audio ./output.mp3` |
| Video | `$NLM download video ./output.mp4` |
| Slides (PDF) | `$NLM download slide-deck ./slides.pdf` |
| Slides (PPTX) | `$NLM download slide-deck ./slides.pptx --format pptx` |
| Report | `$NLM download report ./report.md` |
| Mind map | `$NLM download mind-map ./map.json` |
| Data table | `$NLM download data-table ./data.csv` |
| Quiz | `$NLM download quiz quiz.json` |
| Flashcards | `$NLM download flashcards cards.json` |

## Language Commands

| Task | Command |
|------|---------|
| List languages | `$NLM language list` |
| Get current | `$NLM language get` |
| Set language | `$NLM language set zh_Hans` |

## JSON Output Schemas

```json
// list --json
{"notebooks": [{"id": "...", "title": "...", "created_at": "..."}]}

// source list --json
{"sources": [{"id": "...", "title": "...", "status": "ready|processing|error"}]}

// artifact list --json
{"artifacts": [{"id": "...", "title": "...", "type": "Audio Overview", "status": "in_progress|pending|completed|unknown"}]}
```
