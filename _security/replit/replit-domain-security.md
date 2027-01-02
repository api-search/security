---
api_specs:
- filename: replit-deployments-api-openapi.yml
  format: yaml
  label: Replit Deployments API
  slug: replit-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-deployments-api-openapi.yml
- filename: replit-repls-api-openapi.yml
  format: yaml
  label: Replit Repls API
  slug: replit-repls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-repls-api-openapi.yml
- filename: replit-users-api-openapi.yml
  format: yaml
  label: Replit Users API
  slug: replit-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-users-api-openapi.yml
- filename: replit-approval-requests-api-openapi.yml
  format: yaml
  label: Replit Approval requests API
  slug: replit-approval-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-approval-requests-api-openapi.yml
- filename: replit-budgets-api-openapi.yml
  format: yaml
  label: Replit Budgets API
  slug: replit-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-budgets-api-openapi.yml
- filename: replit-compliance-api-openapi.yml
  format: yaml
  label: Replit Compliance API
  slug: replit-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-compliance-api-openapi.yml
- filename: replit-groups-api-openapi.yml
  format: yaml
  label: Replit Groups API
  slug: replit-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-groups-api-openapi.yml
- filename: replit-members-api-openapi.yml
  format: yaml
  label: Replit Members API
  slug: replit-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-members-api-openapi.yml
- filename: replit-projects-api-openapi.yml
  format: yaml
  label: Replit Projects API
  slug: replit-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-projects-api-openapi.yml
- filename: replit-usage-api-openapi.yml
  format: yaml
  label: Replit Usage API
  slug: replit-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-usage-api-openapi.yml
- filename: replit-workspaces-api-openapi.yml
  format: yaml
  label: Replit Workspaces API
  slug: replit-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: replit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb  6 11:14:56 2027 GMT
  host: replit.com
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
- cert_expires: Feb  6 11:14:56 2027 GMT
  host: api.replit.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Replit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Replit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Replit
provider_slug: replit
slug: replit-domain-security
source_filename: replit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: replit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:14:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.replit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:14:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: replit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/replit/security/replit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Code
- Compiling
- Developer Tools
- Development Environment
- Programming Language
- Version Control
---
