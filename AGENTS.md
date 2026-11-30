# Instructions for changes to the creator service

This repository is a public static frontend for a production service that receives live applications. Never commit credentials, personal data, uploaded files, backups, private logs, or internal operational configuration.

Before changing code, inspect the current repository state and the matching API and frontend version. Changes must preserve in-progress guest drafts, uploaded files, already-open pages, submitted profiles, account ownership, internal review privacy, consent records, and compatibility between frontend and API. Test in an isolated environment before publication. Do not use real applications or send external messages as test data.

After every functional or operational change, update the relevant service documentation in the associated workspace: architecture for data/API/security changes; operations for deployment, backups, logs, monitoring and recovery; development for tests and workflows; decisions for behavior and limitations; and the changelog for the actual change, environment, versions and verification. The private workspace documentation is normally under `creator-service/` and must not be copied into this public repository. If that documentation is not available in the current environment, report which updates remain outstanding; do not claim it was updated.

Check user instructions about test versus production publication. When a release is authorized, verify current branch and deployment configuration, use backward-compatible changes, preserve live data, and verify published assets and API after release. Never restore an old database over new submissions or rewrite production history to roll back.

When changing accounts.js, update its ?v= version in index.html to the new file's Git blob SHA and publish both changes together or in a safe compatible sequence. Verify the published HTML and script; browsers may keep cached HTML for up to its cache lifetime.
