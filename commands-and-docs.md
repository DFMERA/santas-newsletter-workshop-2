Docs about GitHub Agentic Workflows
https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-github-agentic-workflows

Example of creating an agent workflow
```
Generate a workflow that creates a daily repo status report for a maintainer. Use the instructions at https://github.com/github/gh-aw/blob/main/create.md
```

Install an agent workflow
```
gh extension install github/gh-aw
```

Create a skill and compile an agent workflow
```
gh aw init
gh aw compile
```

Run an agent workflow
```
gh aw run YOUR-WORKFLOW-NAME
```

Documentation
https://docs.github.com/en/copilot/how-tos/github-agentic-workflows/quickstart
https://docs.github.com/en/copilot/how-tos/github-agentic-workflows/creating-github-agentic-workflows

Create a personal access token
https://github.github.com/gh-aw/reference/auth/#copilot_github_token

Example prompts:

```
/agentic-workflows create a new workflow to generate a weekly newsletter edition following `process.md`. The workflow will run mondays 9am and will create the HTML in `page/` and update `newsletter-editions.md` with the new edition and will create a new Pull Request
```

```
Create a workflow for GitHub Agentic Workflows using https://raw.githubusercontent.com/github/gh-aw/main/create.md
create a new workflow to generate a weekly newsletter edition following `process.md`. The workflow will run mondays 9am and will create the HTML in `page/` and update `newsletter-editions.md` with the new edition and will create a new Pull Request
```

```
/agentic-workflows create a new workflow to approve and merge pull requests automatically that starts with the prefix "[newsletter]"
```