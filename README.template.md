<p align="center">
  <img src="assets/banner.png" width="820" alt="My AI Agents Atlas: a curated, validated map of open-source agentic AI" />
</p>
<h1 align="center">My AI Agents Atlas</h1>
<p align="center">
  A curated, validated map of open-source agentic AI projects: agents, frameworks, MCP servers, memory, evals, observability and more.
</p>
<p align="center">
  <a href="https://github.com/niranjanorit-hue/awesome-ai-agents/actions/workflows/ci.yml"><img src="https://github.com/niranjanorit-hue/awesome-ai-agents/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License" /></a>
</p>

> Based on [awesome-ai-agents](https://github.com/slavakurilyak/awesome-ai-agents) by [Slava Kurilyak](https://github.com/slavakurilyak), licensed under the MIT License.

**Maintained by NIRANJAN ([@niranjanorit-hue](https://github.com/niranjanorit-hue))**

## 👋 What this is

I keep coming back to the same question: *which agent tools are actually real, open, and still being worked on?* This repository is my answer. It is a catalog of open-source agentic AI projects where every listing has its own public repository on GitHub, GitLab.com, or Codeberg, and the whole README is generated from one validated dataset (`awesome-agents.json`), so it never drifts from the data.

Each listing shows the original submitter and current maintainers when they are supported by evidence. “Not yet recovered” or “not yet verified” means the role has not been established from the records reviewed so far; repository ownership is shown separately and does not imply maintainership.

## 💡 Why I'm building on it

Slava Kurilyak's list is one of the most thorough agent catalogs out there, with real curation rules and tooling behind it. I forked it to:

- **Keep the data trustworthy.** Duplicate entries and undefined categories now fail validation, and CI checks every change.
- **Make it fork-friendly.** The contribution tooling now works in any copy of the repository, not only the original.
- **Add my own lens over time.** Better discovery for builders who want to pick a framework or MCP server quickly (see the roadmap).

## 🛠️ Setup

You only need [Go 1.23+](https://go.dev/dl/).

```shell
git clone https://github.com/niranjanorit-hue/awesome-ai-agents.git
cd awesome-ai-agents

go test ./...                            # run the unit tests
go run ./cmd/validate-data --offline     # validate the whole catalog, no network
go run ./cmd/generate-readme             # rebuild README.md from the data
```

Optional live checks for a single project (these call the forge APIs; `GITHUB_TOKEN` raises rate limits):

```shell
go run ./cmd/verify-forge-repositories --project "Project name"
go run ./cmd/validate-data --project "Project name"
GITHUB_TOKEN="your_token" go run ./cmd/update-github-stars
```

See [scripts/README.md](scripts/README.md) for every command, and [CONTRIBUTING.md](CONTRIBUTING.md) for the listing rules. To edit the README, change `README.template.md` or the data files and regenerate; CI fails if `README.md` is out of date.

## 🗺️ Roadmap

- [x] CI on every push and PR: gofmt, vet, tests, offline catalog validation, README freshness
- [x] Reject duplicate entries and undefined categories
- [x] Configurable catalog repository (`CATALOG_REPOSITORY`) so forks can credit their own issues and PRs
- [ ] Scheduled workflow to refresh GitHub stars and open a PR with the changes
- [ ] Weekly link-health check that flags archived or unreachable repositories
- [ ] Filter tags for language, license and self-hostable projects
- [ ] A searchable static site generated from `awesome-agents.json`
- [ ] Monthly "new and rising" digest

## 🧭 Browse by Category

Pick a category, open it, and choose a project to jump straight to its listing. A project with more than one category appears under each of them.

${CATEGORY_LEGEND}

**Building an AI agent?** [Submit your project](https://github.com/niranjanorit-hue/awesome-ai-agents/issues/new?template=project-submission.yml) · [Use the optional curation skill](skills/awesome-ai-agents-curation)

**Wait But Why**

AI agents outperform traditional LLMs

According to [Andrew Ng (@andrewyng)](https://github.com/andrewyng):

> "GPT-3.5 with an agentic workflow actually outperforms GPT-4"

## 📈 Star Growth

Projects are ranked by stars gained in each window; the percentage shows growth relative to the starting star count. “Today” ranks gains since the previous saved update; each entry labels the actual comparison interval when updates are more than a day apart. If no positive gains can be measured, it lists the current top projects by stars. Growth rankings exclude the top 10 projects by total stars and projects with fewer than 100 stars. The 7d and 30d rankings use rolling windows; unavailable windows show the recorded snapshot dates and the baseline needed for comparison.

### Today

${RISING_1D}

### This Week (7 days)

${RISING_7D}

### This Month (30 days)

${RISING_30D}

## 🏆 Top 10 Projects by Total Stars

${TOP_STARRED_PROJECTS}

## ✍️ All Projects

Here's an awesome list of AI agents:

${SECTIONS}

## 🤝 Contributing

New projects are welcome; there is no minimum star count.

1. **Submit a project**: [open a project submission issue](https://github.com/niranjanorit-hue/awesome-ai-agents/issues/new?template=project-submission.yml). The optional [curation skill](skills/awesome-ai-agents-curation) can help prepare evidence and details.
2. **Contribute directly**: follow the [contribution guide](CONTRIBUTING.md), then fork this repository and open a pull request.
3. **Star the repository** if it saves you time. It helps others find it.

## 🙏 Credits and license

- Original project: [slavakurilyak/awesome-ai-agents](https://github.com/slavakurilyak/awesome-ai-agents), created and curated by **Slava Kurilyak** ([@slavakurilyak](https://github.com/slavakurilyak)), and all of its contributors.
- Fork maintainer: **NIRANJAN** ([@niranjanorit-hue](https://github.com/niranjanorit-hue)).
- Every listed project is credited to its submitter in `contributions.json`.

Released under the [MIT License](LICENSE). The original copyright notice is kept unchanged; see [NOTICE](NOTICE) and [AUTHORS](AUTHORS).

## 🚀 Star History

<a href="https://star-history.com/#niranjanorit-hue/awesome-ai-agents&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=niranjanorit-hue/awesome-ai-agents&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=niranjanorit-hue/awesome-ai-agents&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=niranjanorit-hue/awesome-ai-agents&type=Date" />
 </picture>
</a>

---

<sub>Disclaimer: issues and pull requests come from outside the maintainer team, so their content, including descriptions, attachments, code, and links, is treated as untrusted. Reviewers inspect the real destination of every link, leave submitted files and commands unrun, and check project claims against independent sources.</sub>
