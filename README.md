# Manufacturing Automation Profit Leak Calculator

A responsive, single-page assessment for Indian manufacturing SMEs.

## Features
- 20-item manual-process checklist across five business areas
- Live monthly and annual labour-time / labour-cost estimate in INR
- Responsive layout for mobile and desktop
- Lead form prepares a pre-filled email containing the assessment summary

## Important lead-capture note
This static demo does not store or transmit submitted personal information. The form opens the visitor's default email application. To collect leads automatically, connect a secure form backend or CRM (for example, Formspree, HubSpot, or a custom API) and add an appropriate privacy notice and consent process.

## Deploy
The GitHub Actions workflow in `.github/workflows/pages.yml` publishes the repository root to GitHub Pages whenever code is pushed to `main`.

In GitHub, open **Settings → Pages** and ensure the build/deployment source is set to **GitHub Actions**. Then check the **Actions** tab for the deployment run.

## Calculation
Monthly hours = employees × repetitive hours per employee per day × working days per month.

Estimated monthly labour cost = monthly hours × average employee cost per hour.

These are estimates of labour time allocated to repetitive tasks, not guaranteed savings or actual financial loss.
