---
api_specs:
- filename: vectranetworks-accounts-api-openapi.yml
  format: yaml
  label: Vectra AI Accounts API
  slug: vectranetworks-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-accounts-api-openapi.yml
- filename: vectranetworks-assignment-outcomes-api-openapi.yml
  format: yaml
  label: Vectra AI Assignment Outcomes API
  slug: vectranetworks-assignment-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-assignment-outcomes-api-openapi.yml
- filename: vectranetworks-assignments-api-openapi.yml
  format: yaml
  label: Vectra AI Assignments API
  slug: vectranetworks-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-assignments-api-openapi.yml
- filename: vectranetworks-detections-api-openapi.yml
  format: yaml
  label: Vectra AI Detections API
  slug: vectranetworks-detections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-detections-api-openapi.yml
- filename: vectranetworks-entities-api-openapi.yml
  format: yaml
  label: Vectra AI Entities API
  slug: vectranetworks-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-entities-api-openapi.yml
- filename: vectranetworks-events-api-openapi.yml
  format: yaml
  label: Vectra AI Events API
  slug: vectranetworks-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-events-api-openapi.yml
- filename: vectranetworks-groups-api-openapi.yml
  format: yaml
  label: Vectra AI Groups API
  slug: vectranetworks-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-groups-api-openapi.yml
- filename: vectranetworks-health-api-openapi.yml
  format: yaml
  label: Vectra AI Health API
  slug: vectranetworks-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-health-api-openapi.yml
- filename: vectranetworks-hosts-api-openapi.yml
  format: yaml
  label: Vectra AI Hosts API
  slug: vectranetworks-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-hosts-api-openapi.yml
- filename: vectranetworks-lockdown-api-openapi.yml
  format: yaml
  label: Vectra AI Lockdown API
  slug: vectranetworks-lockdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-lockdown-api-openapi.yml
- filename: vectranetworks-match-api-openapi.yml
  format: yaml
  label: Vectra AI Match API
  slug: vectranetworks-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-match-api-openapi.yml
- filename: vectranetworks-notes-api-openapi.yml
  format: yaml
  label: Vectra AI Notes API
  slug: vectranetworks-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-notes-api-openapi.yml
- filename: vectranetworks-proxies-api-openapi.yml
  format: yaml
  label: Vectra AI Proxies API
  slug: vectranetworks-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-proxies-api-openapi.yml
- filename: vectranetworks-search-api-openapi.yml
  format: yaml
  label: Vectra AI Search API
  slug: vectranetworks-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-search-api-openapi.yml
- filename: vectranetworks-tagging-api-openapi.yml
  format: yaml
  label: Vectra AI Tagging API
  slug: vectranetworks-tagging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-tagging-api-openapi.yml
- filename: vectranetworks-threat-feeds-api-openapi.yml
  format: yaml
  label: Vectra AI Threat Feeds API
  slug: vectranetworks-threat-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-threat-feeds-api-openapi.yml
- filename: vectranetworks-users-api-openapi.yml
  format: yaml
  label: Vectra AI Users API
  slug: vectranetworks-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectranetworks/openapi/vectranetworks-users-api-openapi.yml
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
  domain: vectra.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 28 21:04:14 2027 GMT
  host: www.vectra.ai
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
- host: platform.vectra.ai
  https: false
  https_record:
    present: false
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: support.vectra.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vectra AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vectra AI, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vectra AI
provider_slug: vectranetworks
slug: vectranetworks-domain-security
source_filename: vectranetworks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vectra.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 21:04:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: platform.vectra.ai\n  https_record:\n    present: false\n  https: false\n- host: support.vectra.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vectra.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vectranetworks/security/vectranetworks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cybersecurity
- Network Detection and Response
- Threat Detection
- Security Operations
- Artificial Intelligence
- SIEM
---
