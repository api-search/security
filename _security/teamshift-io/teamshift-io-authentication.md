---
anonymous_access: false
api_key_in: []
auth_types: []
description: OAuth2 authentication for Google APIs used by TeamShift guides
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TeamShift Authentication
name_suffix: Authentication
oauth_flows: []
overview: TeamShift declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TeamShift
provider_slug: teamshift-io
scheme_count: 1
schemes:
- evidence: With Google's Node.js auth library, ask only for what the first feature needs and add scopes when the user turns on a feature that needs more.
  flows:
  - authorization_code
  how_to_obtain: Create a Google Cloud OAuth client and use the generated authorization URL to obtain user consent.
  name: Google OAuth
  scopes:
  - https://www.googleapis.com/auth/gmail.send
  - https://www.googleapis.com/auth/gmail.readonly
  - https://www.googleapis.com/auth/gmail.metadata
  - https://www.googleapis.com/auth/gmail.compose
  - https://www.googleapis.com/auth/gmail.labels
  - https://mail.google.com/
  type: oauth2
slug: teamshift-io-authentication
source_filename: teamshift-io-authentication.yml
source_heading: Authentication Profile
source_url: https://teamshift.io/tools/permission-planner
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://teamshift.io/tools/permission-planner\nsources:\n- https://teamshift.io/tools/permission-planner\n- https://teamshift.io/guides/ai-agent-gmail-oauth-scopes\n- https://teamshift.io/guides/website-ai-receptionist-local-service\n- https://teamshift.io/guides/workflow-templates-sales-support-onboarding-recruiting\ndescription: OAuth2 authentication for Google APIs used by TeamShift guides\nschemes:\n- type: oauth2\n  name: Google OAuth\n  evidence: With Google's Node.js auth library, ask only for what the first feature needs and add scopes when the user turns on a feature that\n    needs more.\n  flows:\n  - authorization_code\n  scopes:\n  - https://www.googleapis.com/auth/gmail.send\n  - https://www.googleapis.com/auth/gmail.readonly\n  - https://www.googleapis.com/auth/gmail.metadata\n  - https://www.googleapis.com/auth/gmail.compose\n  - https://www.googleapis.com/auth/gmail.labels\n\
  \  - https://mail.google.com/\n  how_to_obtain: Create a Google Cloud OAuth client and use the generated authorization URL to obtain user consent.\ndocs: https://teamshift.io/tools/permission-planner\n"
source_yaml_url: https://artifacts.apis.io/teamshift-io/authentication/teamshift-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Automation
- Text Messaging
- Artificial Intelligence
- Workflows
---
