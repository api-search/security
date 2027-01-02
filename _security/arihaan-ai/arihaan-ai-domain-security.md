---
api_specs:
- filename: arihaan-ai-balance-api-openapi.yml
  format: yaml
  label: Arihaan Balance API
  slug: arihaan-ai-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-balance-api-openapi.yml
- filename: arihaan-ai-companies-api-openapi.yml
  format: yaml
  label: Arihaan Companies API
  slug: arihaan-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-companies-api-openapi.yml
- filename: arihaan-ai-export-api-openapi.yml
  format: yaml
  label: Arihaan Export API
  slug: arihaan-ai-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-export-api-openapi.yml
- filename: arihaan-ai-feed-api-openapi.yml
  format: yaml
  label: Arihaan Feed API
  slug: arihaan-ai-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-feed-api-openapi.yml
- filename: arihaan-ai-jobs-api-openapi.yml
  format: yaml
  label: Arihaan Jobs API
  slug: arihaan-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-jobs-api-openapi.yml
- filename: arihaan-ai-meta-api-openapi.yml
  format: yaml
  label: Arihaan Meta API
  slug: arihaan-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-meta-api-openapi.yml
- filename: arihaan-ai-people-api-openapi.yml
  format: yaml
  label: Arihaan People API
  slug: arihaan-ai-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-people-api-openapi.yml
- filename: arihaan-ai-profile-api-openapi.yml
  format: yaml
  label: Arihaan Profile API
  slug: arihaan-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-profile-api-openapi.yml
- filename: arihaan-ai-rates-api-openapi.yml
  format: yaml
  label: Arihaan Rates API
  slug: arihaan-ai-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-rates-api-openapi.yml
- filename: arihaan-ai-usage-api-openapi.yml
  format: yaml
  label: Arihaan Usage API
  slug: arihaan-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: arihaan.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 11:40:02 2027 GMT
  host: arihaan.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Arihaan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arihaan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Arihaan
provider_slug: arihaan-ai
slug: arihaan-ai-domain-security
source_filename: arihaan-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arihaan.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:40:02 2027 GMT\n  hsts: false\ndomains:\n- domain: arihaan.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arihaan-ai/security/arihaan-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Job
- Job Postings
- Labor Market Data
- Company Data
- People Data
- B2B Data
- MCP
- Recruiting
---
