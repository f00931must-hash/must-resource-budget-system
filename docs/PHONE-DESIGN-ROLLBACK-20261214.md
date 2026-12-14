# Budget phone design rollback — 2026-12-14

Backup branch: `backup/before-phone-design-20261214`.
Backup commit: `2cd30dde13c88c37c0ba661f44e2f6a956eff587`.

This change adds a presentation shell around existing controls. Existing application scripts, permissions, calculations, persistence and Firestore rules are unchanged. No production records were read or written for testing. Only existing authorized tabs are mirrored as apps; no member management is added.

To roll back, revert the phone design merge and redeploy GitHub Pages. Alternatively remove the budget-phone-design.css and budget-phone-design.mjs references from index.html and redeploy. Do not restore or modify the database.

Validation: synthetic DOM test passes, original controls and handlers retained, hidden tabs remain hidden, dynamic tabs supported. Full suite: 57 pass, 1 existing reconciliation failure. The same failure occurs on backup commit (expected 500, actual 2000); financial logic was deliberately unchanged.
