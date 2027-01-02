---
api_specs:
- filename: usewrit-app-agent-api-openapi.yml
  format: yaml
  label: usewrit-app Agent API
  slug: usewrit-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-agent-api-openapi.yml
- filename: usewrit-app-automations-api-openapi.yml
  format: yaml
  label: usewrit-app Automations API
  slug: usewrit-app-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-automations-api-openapi.yml
- filename: usewrit-app-cloud-api-openapi.yml
  format: yaml
  label: usewrit-app Cloud API
  slug: usewrit-app-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-cloud-api-openapi.yml
- filename: usewrit-app-crawl-api-openapi.yml
  format: yaml
  label: usewrit-app Crawl API
  slug: usewrit-app-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-crawl-api-openapi.yml
- filename: usewrit-app-data-api-openapi.yml
  format: yaml
  label: usewrit-app Data API
  slug: usewrit-app-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-data-api-openapi.yml
- filename: usewrit-app-datasets-api-openapi.yml
  format: yaml
  label: usewrit-app Datasets API
  slug: usewrit-app-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-datasets-api-openapi.yml
- filename: usewrit-app-extractors-api-openapi.yml
  format: yaml
  label: usewrit-app Extractors API
  slug: usewrit-app-extractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-extractors-api-openapi.yml
- filename: usewrit-app-files-api-openapi.yml
  format: yaml
  label: usewrit-app Files API
  slug: usewrit-app-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-files-api-openapi.yml
- filename: usewrit-app-keys-api-openapi.yml
  format: yaml
  label: usewrit-app Keys API
  slug: usewrit-app-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-keys-api-openapi.yml
- filename: usewrit-app-monitors-api-openapi.yml
  format: yaml
  label: usewrit-app Monitors API
  slug: usewrit-app-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-monitors-api-openapi.yml
- filename: usewrit-app-personas-api-openapi.yml
  format: yaml
  label: usewrit-app Personas API
  slug: usewrit-app-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-personas-api-openapi.yml
- filename: usewrit-app-runs-api-openapi.yml
  format: yaml
  label: usewrit-app Runs API
  slug: usewrit-app-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-runs-api-openapi.yml
- filename: usewrit-app-secrets-api-openapi.yml
  format: yaml
  label: usewrit-app Secrets API
  slug: usewrit-app-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-secrets-api-openapi.yml
- filename: usewrit-app-selectors-api-openapi.yml
  format: yaml
  label: usewrit-app Selectors API
  slug: usewrit-app-selectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-selectors-api-openapi.yml
- filename: usewrit-app-vault-api-openapi.yml
  format: yaml
  label: usewrit-app Vault API
  slug: usewrit-app-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-vault-api-openapi.yml
- filename: usewrit-app-workflows-api-openapi.yml
  format: yaml
  label: usewrit-app Workflows API
  slug: usewrit-app-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-workflows-api-openapi.yml
- filename: usewrit-app-ws-ticket-api-openapi.yml
  format: yaml
  label: usewrit-app Ws Ticket API
  slug: usewrit-app-ws-ticket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-ws-ticket-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usewrit.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 03:09:37 2027 GMT
  host: usewrit.app
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  4 07:13:47 2027 GMT
  host: api.usewrit.app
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
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: usewrit-app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for usewrit-app, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: usewrit-app
provider_slug: usewrit-app
slug: usewrit-app-domain-security
source_filename: usewrit-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usewrit.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 03:09:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.usewrit.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 07:13:47 2027 GMT\n  hsts: null\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: usewrit.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usewrit-app/security/usewrit-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automation
- MCP
- No-Code
- Software-as-a-Service
---
