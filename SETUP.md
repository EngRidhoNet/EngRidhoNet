# Profile README Deployment Setup

## 1. Repository & Branch
1. Push `README.md`, `assets/agent-architecture.svg`, and `.github/workflows/snake.yml` to the default branch (`main`) of `EngRidhoNet/EngRidhoNet`.
2. Make sure the repository is **Public** so it renders on your GitHub profile.

## 2. Enable Workflow Write Permissions (Required for Contribution Snake)
1. Open `https://github.com/EngRidhoNet/EngRidhoNet/settings/actions`.
2. Under **Workflow permissions**, select **Read and write permissions**.
3. Click **Save**.

## 3. Trigger the Contribution Snake Workflow
1. Open the **Actions** tab in `EngRidhoNet/EngRidhoNet`.
2. Select **Generate Contribution Snake** and click **Run workflow**.
3. Wait ~30 seconds for the job to create the `output` branch with:
   - `github-contribution-grid-snake.svg`
   - `github-contribution-grid-snake-dark.svg`

## 4. Optional Follow-Ups (TODO)
- `TODO`: Add direct repository or live-demo links to the **What I Build** table once public repos/case studies are published.
- `TODO`: If you want a self-hosted GitHub Stats card (languages, commits, PRs) without third-party rate limits, add a scheduled GitHub Action (e.g., `lowlighter/metrics` with a `METRICS_TOKEN` PAT) committing to `assets/` or `output`.
