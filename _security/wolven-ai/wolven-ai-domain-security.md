---
api_specs:
- filename: wolven-ai-applications-api-openapi.yml
  format: yaml
  label: Wolven Applications API
  slug: wolven-ai-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-applications-api-openapi.yml
- filename: wolven-ai-candidates-api-openapi.yml
  format: yaml
  label: Wolven Candidates API
  slug: wolven-ai-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-candidates-api-openapi.yml
- filename: wolven-ai-company-api-openapi.yml
  format: yaml
  label: Wolven Company API
  slug: wolven-ai-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-company-api-openapi.yml
- filename: wolven-ai-dashboard-api-openapi.yml
  format: yaml
  label: Wolven Dashboard API
  slug: wolven-ai-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-dashboard-api-openapi.yml
- filename: wolven-ai-interviews-api-openapi.yml
  format: yaml
  label: Wolven Interviews API
  slug: wolven-ai-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-interviews-api-openapi.yml
- filename: wolven-ai-offers-and-feedback-api-openapi.yml
  format: yaml
  label: Wolven Offers and feedback API
  slug: wolven-ai-offers-and-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-offers-and-feedback-api-openapi.yml
- filename: wolven-ai-offices-api-openapi.yml
  format: yaml
  label: Wolven Offices API
  slug: wolven-ai-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-offices-api-openapi.yml
- filename: wolven-ai-profile-api-openapi.yml
  format: yaml
  label: Wolven Profile API
  slug: wolven-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-profile-api-openapi.yml
- filename: wolven-ai-public-jobs-api-openapi.yml
  format: yaml
  label: Wolven Public jobs API
  slug: wolven-ai-public-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-public-jobs-api-openapi.yml
- filename: wolven-ai-reports-api-openapi.yml
  format: yaml
  label: Wolven Reports API
  slug: wolven-ai-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-reports-api-openapi.yml
- filename: wolven-ai-role-team-api-openapi.yml
  format: yaml
  label: Wolven Role team API
  slug: wolven-ai-role-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-role-team-api-openapi.yml
- filename: wolven-ai-roles-api-openapi.yml
  format: yaml
  label: Wolven Roles API
  slug: wolven-ai-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-roles-api-openapi.yml
- filename: wolven-ai-scheduling-api-openapi.yml
  format: yaml
  label: Wolven Scheduling API
  slug: wolven-ai-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-scheduling-api-openapi.yml
- filename: wolven-ai-scorecards-api-openapi.yml
  format: yaml
  label: Wolven Scorecards API
  slug: wolven-ai-scorecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-scorecards-api-openapi.yml
- filename: wolven-ai-team-api-openapi.yml
  format: yaml
  label: Wolven Team API
  slug: wolven-ai-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-team-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wolven.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 16 04:11:55 2027 GMT
  host: wolven.ai
  hsts: true
  hsts_max_age: 31536000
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
name: Wolven Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wolven, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wolven
provider_slug: wolven-ai
slug: wolven-ai-domain-security
source_filename: wolven-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wolven.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 04:11:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wolven.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wolven-ai/security/wolven-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Applicant Tracking
- Recruiting
- Hiring
- Human Resources
- MCP
- Webhook
---
