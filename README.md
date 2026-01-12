# Claude Transcript Reader

A simple tool to read Claude Code session history as a scrollable, formatted transcript.

## The Problem

Claude Code automatically compacts older parts of long conversations to manage context. Sometimes you're not done reading something when it gets compacted out of view, or you want to refer back to earlier parts of the conversation while the session is still running.

## The Solution

Claude Code stores full session transcripts as JSONL files at:

```
~/.claude/projects/<project-path-slug>/<session-id>.jsonl
```

This tool reads those files and displays them as readable, color-coded conversations you can scroll through in your terminal.

## Installation

Requires Python 3.8+. No external dependencies.

```bash
# Clone the repo
git clone https://github.com/k4therin2/claude-transcript-reader.git
cd claude-transcript-reader

# Option 1: Symlink to ~/bin (recommended for easy access)
mkdir -p ~/bin
ln -s "$(pwd)/claude-transcript-reader" ~/bin/claude-transcript-reader

# Add ~/bin to your PATH permanently (if not already there)
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc  # or ~/.zshrc for zsh
source ~/.bashrc

# Option 2: Just run it directly
./claude-transcript-reader /path/to/session.jsonl
```

## Usage

```bash
# Basic usage - pipe to less for scrolling
claude-transcript-reader /path/to/session.jsonl | less -R

# Clean view without tool calls
claude-transcript-reader /path/to/session.jsonl --no-tools | less -R

# Clean view without thinking blocks
claude-transcript-reader /path/to/session.jsonl --no-thinking | less -R

# Cleanest view - just the conversation
claude-transcript-reader /path/to/session.jsonl --no-tools --no-thinking | less -R
```

### Finding Your Session Files

**Easiest way:** Just ask Claude for the session ID. It knows which session you're in.

```bash
# Then run in another terminal:
claude-transcript-reader ~/.claude/projects/<project-slug>/<session-id>.jsonl | less -R
```

Or find it yourself:

```bash
# List recent sessions for a project
ls -lt ~/.claude/projects/<project-slug>/*.jsonl | head -10

# Or search by content
grep -l "something you said" ~/.claude/projects/*/*.jsonl
```

**Tip:** If you just need to know what was discussed (not scroll through it), you can also ask Claude directly: "Can you read the full transcript of this session and tell me what we discussed about X?" Claude can read the JSONL files.

## Options

| Flag | Description |
|------|-------------|
| `--no-tools` | Hide tool call and result messages for cleaner reading |
| `--no-thinking` | Hide Claude's thinking block summaries |
| `-h, --help` | Show help message |

## Output Format

The transcript displays:
- **USER** messages in cyan
- **ASSISTANT** messages in green
- Timestamps for each message
- Tool calls and results (dimmed, optional)
- Thinking block summaries (dimmed, optional)

## Why This Tool?

There are fancier options out there (Electron apps, web UIs, VS Code extensions). This one is for people who:
- Want to stay in the terminal
- Don't want to install Node/Electron/etc
- Are on a minimal server or SSH session
- Just need to quickly scroll through a session

## Alternatives

If you want something with a GUI:
- [claude-code-history-viewer](https://github.com/yanicklandry/claude-code-history-viewer) - Electron desktop app
- [claude-code-viewer](https://github.com/d-kimuson/claude-code-viewer) - Web-based with search
- [Claude Code Assist](https://marketplace.visualstudio.com/items?itemName=agsoft.claude-history-viewer) - VS Code extension

## License

MIT
