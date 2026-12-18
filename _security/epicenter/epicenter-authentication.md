---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Epicenter Authentication
name_suffix: Authentication
oauth_flows: []
overview: Epicenter declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Epicenter
provider_slug: epicenter
scheme_count: 1
schemes:
- description: Epicenter publishes no credential scheme. "One person per Epicenter. Anyone who can reach your Epicenter's computer can do everything in it. There are no accounts." (epicenter.md). Serve listens on 127.0.0.1:4747 and refuses a request Tailscale Funnel delivered, a Host that is not loopback, an IP literal or *.ts.net, and an Origin on another host (core README).
  evidence:
  - https://epicenter.md/
  - https://github.com/EpicenterHQ/epicenter/blob/main/packages/core/README.md
  name: loopback-only, no accounts
  type: none
slug: epicenter-authentication
source_filename: epicenter-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://github.com/EpicenterHQ/epicenter/blob/main/packages/core/README.md\ndocs: https://epicenter.md/\nschemes:\n- type: none\n  name: loopback-only, no accounts\n  description: 'Epicenter publishes no credential scheme. \"One person per Epicenter. Anyone who can reach your Epicenter''s computer can do everything in it. There are no accounts.\" (epicenter.md). Serve listens on 127.0.0.1:4747 and refuses a request Tailscale Funnel delivered, a Host that is not loopback, an IP literal or *.ts.net, and an Origin on another host (core README).'\n  evidence:\n  - https://epicenter.md/\n  - https://github.com/EpicenterHQ/epicenter/blob/main/packages/core/README.md\nnote: OAuth handlers inside an app are listed under \"Not built yet\" in the core README.\n"
source_yaml_url: https://artifacts.apis.io/epicenter/authentication/epicenter-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Personal Software
- Local-First
- Open Source
- TypeScript
- Developer Framework
- Speech To Text
---
