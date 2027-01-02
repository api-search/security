---
api_specs:
- filename: kelam-sh-allowlist-number-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Allowlist Number API
  slug: kelam-sh-allowlist-number-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-allowlist-number-api-openapi.yml
- filename: kelam-sh-balance-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Balance API
  slug: kelam-sh-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-balance-api-openapi.yml
- filename: kelam-sh-build-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Build API
  slug: kelam-sh-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-build-api-openapi.yml
- filename: kelam-sh-build-view-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Build View API
  slug: kelam-sh-build-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-build-view-api-openapi.yml
- filename: kelam-sh-call-status-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Call Status API
  slug: kelam-sh-call-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-call-status-api-openapi.yml
- filename: kelam-sh-create-agent-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Create Agent API
  slug: kelam-sh-create-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-create-agent-api-openapi.yml
- filename: kelam-sh-health-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Health API
  slug: kelam-sh-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-health-api-openapi.yml
- filename: kelam-sh-list-agents-api-openapi.yml
  format: yaml
  label: Nousdata Inc. List Agents API
  slug: kelam-sh-list-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-list-agents-api-openapi.yml
- filename: kelam-sh-place-call-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Place Call API
  slug: kelam-sh-place-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-place-call-api-openapi.yml
- filename: kelam-sh-top-up-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Top Up API
  slug: kelam-sh-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-top-up-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kelam.sh
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 21:46:04 2027 GMT
  host: kelam.sh
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 23:17:59 2027 GMT
  host: call.kelam.sh
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nousdata Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nousdata Inc., probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Nousdata Inc.
provider_slug: kelam-sh
slug: kelam-sh-domain-security
source_filename: kelam-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kelam.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:46:04 2027 GMT\n  hsts: false\n- host: call.kelam.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:17:59 2027 GMT\n  hsts: null\ndomains:\n- domain: kelam.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kelam-sh/security/kelam-sh-domain-security.yml
summary_line: TLSv1.3
tags:
- CLI
- Voice Agents
- Installer
- Homebrew
- Python
---
