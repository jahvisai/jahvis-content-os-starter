# Systems

A system is a tool you build 1 time and use many times. Each course system gets 1 folder here.

## Which folder to open

- Open a session in `systems/<name>/` to BUILD or fix that system.
- Open a session in `content/` to USE it.

## The systems

| Folder | What it does | Lessons that build it |
|---|---|---|
| `analytics` | Saves the numbers from your own posts and shows what wins. | "Your Own Analytics (what actually wins)" |
| `competitor-research` | Finds creators who post about your topic and shows which of their posts got the most views. | "Steal Competitor Data (the scraper)", "Competitor Analysis" |
| `idea-pipeline` | Collects post ideas from saved posts and trends into 1 list you approve. | "Saves to Ideas (harvest your swipe file)", "The Content Cockpit (capstone)", "Weekly Content Plan" |
| `hook-engine` | Writes and ranks opening lines, then turns the best one into a script. | "Hook Generation (The Hook Engine)", "Script Writing (The Filming Card)" |
| `carousels` | Turns 1 topic into finished slides in your brand. | "Carousel Production Pipeline" |
| `video-editor` | Cuts your raw clips, adds captions and checks the video before you post. | "Edit Your Video With Claude", "Video QC Before You Post" |
| `publishing` | Posts a finished piece to your accounts after your yes. | "Social Autopilot", "What Worked This Week" |
| `comments-and-dms` | Drafts replies to comments and messages. | "Reply to Every Comment" |

## Rules for every system

- 1 system, 1 folder. Its code and settings stay in it. Finished work goes to `pipeline/`, `library/` or `research/`.
- If a lesson names a different folder, follow the lesson. Then write that folder name in the system's `AGENTS.md`.
- Each system has a Status line at the top of its own `AGENTS.md`. Test a system that says "not built yet" only in a session opened in its folder.
- A system may need a key (a secret code for an app). The owner pastes it in the `.env` file that the lesson names. Never put it in another file or in the chat.
- A system that is not in this table gets its own folder with `AGENTS.md` and `CLAUDE.md`, plus 1 row here.
