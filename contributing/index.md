# Contributing to Changers

We welcome contributions! This guide covers code, docs, design, and community.

## Ways to Contribute

| Area | How to Start |
|---|---|
| **Code** | Pick a "good first issue" on GitHub, fork, PR |
| **Documentation** | Edit `.md` files in this repo, PR |
| **Design** | Join the Design Discord, share mockups |
| **Translation** | Add a language folder, translate guides |
| **Testing** | Run the test suite, report bugs, write tests |
| **Community** | Answer questions, mentor newcomers, moderate |

## Development Setup

```bash
# Clone the platform repo
git clone https://github.com/changersadmin/Changers.git
cd Changers/web
npm ci
npm run dev  # http://localhost:3000
```

**Requirements:** Node 24, pnpm (or npm), Git

## Code Standards

- **TypeScript** strict mode
- **ESLint + Prettier** (run `npm run lint`)
- **Tests:** vitest (unit), Playwright (e2e)
- **Commits:** Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`)
- **PRs:** One feature/fix per PR, link the issue

## Documentation Standards

- **Markdown** with front matter for title/date
- **Clear headings** (H1 → H2 → H3)
- **Code blocks** with language tags
- **Links** relative within this repo
- **Images** in `assets/` folder, referenced relatively

## Design Standards

- **Tokens:** Use Changers design tokens (colours, spacing, type)
- **Accessibility:** WCAG 2.2 AA minimum
- **Responsive:** Mobile-first, test at 375px, 768px, 1440px
- **Dark mode:** All components must support it

## Review Process

1. PR opened → CI runs (type-check, lint, test, build)
2. Maintainer review (1–2 days target)
3. Address feedback → re-review
4. Approved → squash merge to `main`

## Community

- **Discord:** [invite link] — chat, help, announcements
- **GitHub Discussions** — ideas, questions, show-and-tell
- **Monthly call** — first Thursday, 18:00 UTC

## Code of Conduct

All contributors follow our [Code of Conduct](../policies/code-of-conduct.md).

## License

By contributing, you agree your contributions are licensed under the project's licence (MIT for code, CC-BY-4.0 for docs).

---

*Thank you for making Changers better!*  
*Questions? `changersadmin@gmail.com`*