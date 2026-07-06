# HVAC Minor Renovations Guidance Dashboard

This repository hosts an interactive HTML dashboard for organizing the HVAC Minor Renovations guidance project.

## Dashboard Features

- Guide Structure & Crosswalk
- Workflow & Deliverables
- Framework checkboxes for CHPS, LEED v5, WELL v2, and Living Building Challenge
- Add, edit, move, and remove guide sections
- Comment box for each section
- Browser local storage for saved edits/checks/comments

## How to Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html` to the repository.
3. Go to **Settings**.
4. Open **Pages** from the left menu.
5. Under **Build and deployment**, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
6. Click **Save**.
7. Wait 1–3 minutes.
8. Your dashboard will be available at:

```text
https://YOUR-USERNAME.github.io/YOUR-REPOSITORY-NAME/
```

## Important Note

The dashboard saves edits, comments, and checked boxes in each user's browser using local storage. This means changes are not shared between users automatically. For a shared multi-user version, the dashboard should be converted into a web app with a backend database.
