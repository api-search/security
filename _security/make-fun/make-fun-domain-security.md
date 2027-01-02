---
api_specs:
- filename: make-fun-admin-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Admin API
  slug: make-fun-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-admin-api-openapi.yml
- filename: make-fun-agent-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Agent API
  slug: make-fun-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-agent-api-openapi.yml
- filename: make-fun-agent-prompt-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Agent Prompt API
  slug: make-fun-agent-prompt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-agent-prompt-api-openapi.yml
- filename: make-fun-archive-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Archive API
  slug: make-fun-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-archive-api-openapi.yml
- filename: make-fun-claims-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Claims API
  slug: make-fun-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-claims-api-openapi.yml
- filename: make-fun-community-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Community API
  slug: make-fun-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-community-api-openapi.yml
- filename: make-fun-competitions-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Competitions API
  slug: make-fun-competitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-competitions-api-openapi.yml
- filename: make-fun-entries-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Entries API
  slug: make-fun-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-entries-api-openapi.yml
- filename: make-fun-export-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Export API
  slug: make-fun-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-export-api-openapi.yml
- filename: make-fun-sponsor-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Sponsor API
  slug: make-fun-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-sponsor-api-openapi.yml
- filename: make-fun-submissions-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Submissions API
  slug: make-fun-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-submissions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: make.fun
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - google
hosts:
- cert_expires: Feb 10 06:02:38 2027 GMT
  host: make.fun
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EZO Labs Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EZO Labs Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: EZO Labs Inc.
provider_slug: make-fun
slug: make-fun-domain-security
source_filename: make-fun-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: make.fun\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 06:02:38 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: make.fun\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/make-fun/security/make-fun-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Bounties
- USDC
- Solana
---
