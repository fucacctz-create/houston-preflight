# 🚀 Houston Preflight

**Mission Control for App Launches**

Preflight safety scanner that detects critical security vulnerabilities before deployment.

## What It Does

Houston Preflight runs a comprehensive security check on your web app before you ship it to production. Point it at your GitHub repo, and it tells you if you're about to launch with serious security holes.

### Key Features

- **GitHub URL Scanning**: Paste your repo URL, get instant analysis
- **Vulnerability Detection**: Finds outdated packages, CVEs, and security issues
- **Secrets Scanner**: Catches exposed API keys and credentials
- **AI Security Analysis**: Claude identifies code-level security anti-patterns
- **Launch Report**: Clear go/no-go decision with actionable fixes

## Built For

- Solo founders building with AI
- Non-technical indie makers
- Startups without security teams
- AI-generated codebases that need validation

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Styling**: Tailwind CSS + shadcn/ui
- **AI**: Anthropic Claude API
- **Deployment**: Vercel
- **Orchestration**: Ralph Wiggum loop technique

## Setup Instructions

### Prerequisites

- Node.js 18+
- GitHub account
- Anthropic API key

### Installation

```bash
# Clone the repository
git clone https://github.com/fucacctz-create/houston-preflight.git
cd houston-preflight

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Add your API keys to .env.local

# Run development server
npm run dev
```

Visit `http://localhost:3000` to see the app.

### Environment Variables

```env
GITHUB_TOKEN=your_github_token_here
ANTHROPIC_API_KEY=your_claude_api_key_here
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## Usage

1. **Enter GitHub URL**: Paste your repository URL
2. **Start Scan**: Click "Run Preflight Check"
3. **Review Report**: See your launch status and vulnerabilities
4. **Fix Issues**: Copy-paste provided solutions
5. **Re-scan**: Verify fixes worked

## AI Orchestration

This project uses the **Ralph Wiggum loop technique** for development:

- Human provides specification (HOUSTON_SPEC.yaml)
- AI agent builds implementation iteratively
- Loop continues until completion criteria met
- No manual coding required

See `RALPH_PROMPT.md` for the full orchestration prompt.

## Development Workflow

### For AI Agents

If you're Claude or another AI building this:

1. Read `HOUSTON_SPEC.yaml` for product requirements
2. Follow `RALPH_PROMPT.md` for implementation steps
3. Work through phases systematically
4. Test after each phase
5. Output **HOUSTON_READY** when complete

### For Humans

If you're modifying the code:

1. Update specifications in `HOUSTON_SPEC.yaml`
2. Run Ralph loop to regenerate code
3. Test thoroughly
4. Deploy to Vercel

## Deployment

### Vercel (Recommended)

1. Push to GitHub
2. Connect repo to Vercel
3. Add environment variables
4. Deploy

```bash
# Or deploy via CLI
vercel --prod
```

## Roadmap

### MVP (v1.0) ✅
- [x] GitHub URL scanning
- [x] npm audit integration
- [x] Secrets detection
- [x] Launch report dashboard

### Future Features
- [ ] CI/CD integration
- [ ] Vercel one-click integration
- [ ] Auto-fix PR generation
- [ ] Continuous monitoring
- [ ] Slack/Discord notifications

## Pricing

- **Free**: 3 scans/month, public repos only
- **Pro** ($19/mo): Unlimited scans, private repos, AI analysis, CI/CD integration

## Contributing

This is a solo founder project built with AI orchestration. Contributions welcome!

1. Fork the repo
2. Create a feature branch
3. Update HOUSTON_SPEC.yaml if needed
4. Submit a PR

## License

MIT © FlatFinder AI

## Links

- **Website**: (Coming soon)
- **Documentation**: See this README
- **Support**: Open an issue

## Credits

Built by a non-coder using:
- Claude (Anthropic) for code generation
- Ralph Wiggum loop technique
- GitHub Codespaces for development
- Vercel for deployment

---

**Houston, we don't have a problem.** 🚀
