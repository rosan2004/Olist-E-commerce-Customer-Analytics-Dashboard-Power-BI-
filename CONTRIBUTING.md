# Contributing

Thank you for considering a contribution to the Olist E-Commerce Customer Analytics Dashboard. Contributions that improve the report, explain its DAX logic, or clarify its documentation are welcome.

## Before you begin

- Check existing issues and pull requests to avoid duplicating work.
- For a substantial change, open an issue first to discuss the proposed approach.
- Do not add the raw Olist dataset or other large/private data files. Link to the public source instead.
- Keep report measures consistent with the definitions documented in [`DAX_Formulas.md`](DAX_Formulas.md).

## Fork and branch

1. Fork this repository on GitHub.
2. Clone your fork and configure the original repository as `upstream`:

   ```bash
   git clone https://github.com/<your-username>/Olist-E-commerce-Customer-Analytics-Dashboard-Power-BI-.git
   cd Olist-E-commerce-Customer-Analytics-Dashboard-Power-BI-
   git remote add upstream https://github.com/rosan2004/Olist-E-commerce-Customer-Analytics-Dashboard-Power-BI-.git
   ```

3. Create a focused branch from `main`:

   ```bash
   git switch main
   git pull upstream main
   git switch -c docs/describe-your-change
   ```

## Make and verify your changes

- Keep changes focused and preserve the existing dashboard behavior unless a change is intentional and described.
- If you update the PBIX report, open it in Power BI Desktop and manually verify the affected page, visuals, slicers, and measures.
- If you update documentation or screenshots, check that links and image paths work in the repository.
- Do not add a package manifest unless the project gains a real dependency-based application or automation.

## Commit and submit a pull request

1. Review your changes, then stage and commit them:

   ```bash
   git add <changed-files>
   git commit -m "docs: describe your change"
   ```

2. Push the branch to your fork:

   ```bash
   git push -u origin docs/describe-your-change
   ```

3. Open a pull request from your branch to this repository's `main` branch.
4. Describe the motivation, summarize the changes, and include screenshots for visual report updates. Mention any manual checks you performed.
5. Respond to review feedback with follow-up commits on the same branch.
