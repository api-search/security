---
anonymous_access: false
api_key_in: []
auth_types: []
description: BackupDrill uses OAuth2 to authorize access to a Supabase project and requires S3‑compatible credentials for bucket storage.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: BackupDrill Authentication
name_suffix: Authentication
oauth_flows: []
overview: BackupDrill declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: BackupDrill
provider_slug: backupdrill-com
scheme_count: 1
schemes:
- evidence: 'You authorize BackupDrill on the organization you pick, then choose the project. The consent screen shows two scopes: Database (read + write) and Projects (read).'
  flows:
  - authorization_code
  how_to_obtain: Click “Connect Supabase” in the BackupDrill UI, which redirects to Supabase’s OAuth consent screen.
  name: Supabase Connect
  scopes:
  - Database (read + write)
  - Projects (read)
  type: oauth2
slug: backupdrill-com-authentication
source_filename: backupdrill-com-authentication.yml
source_heading: Authentication Profile
source_url: https://backupdrill.com/docs/buckets
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://backupdrill.com/docs/buckets\nsources:\n- https://backupdrill.com/docs/buckets\n- https://backupdrill.com/docs/quickstart\ndescription: BackupDrill uses OAuth2 to authorize access to a Supabase project and requires S3‑compatible credentials for bucket storage.\nschemes:\n- type: oauth2\n  name: Supabase Connect\n  evidence: 'You authorize BackupDrill on the organization you pick, then choose the project. The consent screen shows two scopes: Database (read\n    + write) and Projects (read).'\n  flows:\n  - authorization_code\n  scopes:\n  - Database (read + write)\n  - Projects (read)\n  how_to_obtain: Click “Connect Supabase” in the BackupDrill UI, which redirects to Supabase’s OAuth consent screen.\nnote: The documentation does not provide explicit token or authorization URLs, nor does it describe header or query placement for the S3 access\n  keys; therefore those details\
  \ are omitted.\ndocs: https://backupdrill.com/docs/buckets\n"
source_yaml_url: https://artifacts.apis.io/backupdrill-com/authentication/backupdrill-com-authentication.yml
summary_line: 1 scheme
tags:
- Backup
- Storage
- Supabase
- Backups
- Restore Drills
---
