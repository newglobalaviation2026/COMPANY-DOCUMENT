# Global Aviation — Company Document (Firebase edition)
Deployment: existing GitHub Pages repository `newglobalaviation2026/COMPANY-DOCUMENT`.

- Use `index.html` as the root page. Firebase project: `e-project-aviation`.
- Shared Firebase application name `skyops-crew-sso` and API key match Crew Room, allowing existing signed-in sessions on the same GitHub Pages origin. Account authorization is from `skyopsCrewProfiles/{uid}`, not browser storage. Inactive/missing accounts are blocked.
- Superadmin/Admin may manage divisions, categories and documents. User reads/downloads general company documents. HRD PDF access is restricted to Admin/Superadmin by default. Superadmin can access Crew Room administration via a link.
- PDF uploads: 50 MiB max each, binary chunks in Firestore. No public download URL; retrieving a PDF requires the active account. Metadata and organization use real-time snapshots; optimistic version checks prevent overwriting a concurrent document edit.
- Do NOT upload actual company PDFs into this public Git repository.
- Before production use, append the precise blocks in `company-document.merge.rules` inside the live `match /databases/{database}/documents` block. Do NOT replace all rules. Check for wildcard grants and confirm the three new collections. Preserve other application rules.
- The portal menu can be created via Crew Room Admin > menu settings with URL https://newglobalaviation2026.github.io/COMPANY-DOCUMENT/; choose authorized positions.
- Previous local-browser PDFs are not automatically migrated. Upload them again using an authorized Admin account.
- Validation: JavaScript syntax checked; production authorization/login, uploads, replacement, download, concurrent device updates and negative authorization tests must be verified before operational use.
