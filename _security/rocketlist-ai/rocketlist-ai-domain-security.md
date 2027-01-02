---
api_specs:
- filename: rocketlist-ai-companies-api-openapi.yml
  format: yaml
  label: Rocketlist Companies API
  slug: rocketlist-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlist-ai/openapi/rocketlist-ai-companies-api-openapi.yml
- filename: rocketlist-ai-headline-stats-api-openapi.yml
  format: yaml
  label: Rocketlist Headline Stats API
  slug: rocketlist-ai-headline-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlist-ai/openapi/rocketlist-ai-headline-stats-api-openapi.yml
- filename: rocketlist-ai-health-api-openapi.yml
  format: yaml
  label: Rocketlist Health API
  slug: rocketlist-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlist-ai/openapi/rocketlist-ai-health-api-openapi.yml
- filename: rocketlist-ai-investors-api-openapi.yml
  format: yaml
  label: Rocketlist Investors API
  slug: rocketlist-ai-investors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlist-ai/openapi/rocketlist-ai-investors-api-openapi.yml
- filename: rocketlist-ai-jobs-api-openapi.yml
  format: yaml
  label: Rocketlist Jobs API
  slug: rocketlist-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlist-ai/openapi/rocketlist-ai-jobs-api-openapi.yml
- filename: rocketlist-ai-public-api-openapi.yml
  format: yaml
  label: Rocketlist Public API
  slug: rocketlist-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlist-ai/openapi/rocketlist-ai-public-api-openapi.yml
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
  domain: rocketlist.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 00:23:04 2027 GMT
  host: rocketlist.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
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
name: Rocketlist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rocketlist, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rocketlist
provider_slug: rocketlist-ai
slug: rocketlist-ai-domain-security
source_filename: rocketlist-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rocketlist.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 00:23:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rocketlist.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rocketlist-ai/security/rocketlist-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Job Matching
- Startups
- Recruiting
---
