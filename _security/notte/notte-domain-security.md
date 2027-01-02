---
api_specs:
- filename: notte-agents-api-openapi.yml
  format: yaml
  label: Notte Agents API
  slug: notte-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notte/openapi/notte-agents-api-openapi.yml
- filename: notte-health-api-openapi.yml
  format: yaml
  label: Notte Health API
  slug: notte-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notte/openapi/notte-health-api-openapi.yml
- filename: notte-page-api-openapi.yml
  format: yaml
  label: Notte Page API
  slug: notte-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notte/openapi/notte-page-api-openapi.yml
- filename: notte-personas-api-openapi.yml
  format: yaml
  label: Notte Personas API
  slug: notte-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notte/openapi/notte-personas-api-openapi.yml
- filename: notte-scraping-api-openapi.yml
  format: yaml
  label: Notte Scraping API
  slug: notte-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notte/openapi/notte-scraping-api-openapi.yml
- filename: notte-sessions-api-openapi.yml
  format: yaml
  label: Notte Sessions API
  slug: notte-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notte/openapi/notte-sessions-api-openapi.yml
- filename: notte-vaults-api-openapi.yml
  format: yaml
  label: Notte Vaults API
  slug: notte-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notte/openapi/notte-vaults-api-openapi.yml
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
  domain: notte.cc
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Jan 24 20:13:49 2027 GMT
  host: notte.cc
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 14:17:48 2027 GMT
  host: docs.notte.cc
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 26 22:29:28 2027 GMT
  host: api.notte.cc
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Notte Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Notte, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Notte
provider_slug: notte
slug: notte-domain-security
source_filename: notte-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: notte.cc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 20:13:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.notte.cc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:17:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.notte.cc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 22:29:28 2027 GMT\n  hsts: null\ndomains:\n- domain: notte.cc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/notte/security/notte-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Web Agents
- Browser Automation
- Sessions
- Web Scraping
---
