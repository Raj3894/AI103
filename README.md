# AI-103 Field Academy

A static, interactive study companion mapped to the Microsoft AI-103 study guide. It contains five exam domains and 35 topic lessons (concept explanations, decision guidance, workflow diagrams, Azure configuration walkthroughs, lab challenges, Python configuration scaffolds and topic checks).

## Run locally
- Extract the ZIP and open this folder in VS Code.
- Run `python -m http.server 8000` from this folder.
- Browse to `http://localhost:8000`.
- No npm install or build step is required.

## Deploy to Vercel
1. Push the contents of this folder to your GitHub repository.
2. Import the repository in Vercel.
3. Framework Preset: **Other**.
4. Build command: leave empty.
5. Output directory: `.` (project root).
6. Deploy.

## Security design
- Static-only site: no backend, account system, database or API credentials.
- No runtime JavaScript packages or third-party JS libraries.
- No API keys or secrets are collected or stored.
- Study progress is stored only in browser localStorage and is not uploaded.
- User-controlled search text is used only for text filtering; it is not inserted as HTML.
- External documentation links use `rel="noopener noreferrer"`.
- Python examples are configuration scaffolds and contain no secrets.

No software can be guaranteed vulnerability-free. This design reduces attack surface but is not a formal security certification. Review hosting settings and changes before publishing.

## Study notes
Content is mapped to Microsoft's published AI-103 skills. Product labels, SDKs, model availability, portal UI, quotas and pricing can change by tenant, region and date. Verify current instructions in official documentation before creating billable Azure resources. Practice questions are original learning questions, not official or leaked exam items.

Official study guide: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/AI-103
