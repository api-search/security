---
api_specs:
- filename: alienvault-indicators-api-openapi.yml
  format: yaml
  label: AlienVault Indicators API
  slug: alienvault-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alienvault/openapi/alienvault-indicators-api-openapi.yml
- filename: alienvault-pulses-api-openapi.yml
  format: yaml
  label: AlienVault Pulses API
  slug: alienvault-pulses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alienvault/openapi/alienvault-pulses-api-openapi.yml
- filename: alienvault-search-api-openapi.yml
  format: yaml
  label: AlienVault Search API
  slug: alienvault-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alienvault/openapi/alienvault-search-api-openapi.yml
- filename: alienvault-users-api-openapi.yml
  format: yaml
  label: AlienVault Users API
  slug: alienvault-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alienvault/openapi/alienvault-users-api-openapi.yml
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
  domain: alienvault.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
hosts:
- cert_expires: Mar  2 21:03:36 2027 GMT
  host: alienvault.com
  hsts: null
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
- cert_expires: Jun  3 14:33:26 2027 GMT
  host: otx.alienvault.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AlienVault Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AlienVault, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AlienVault
provider_slug: alienvault
slug: alienvault-domain-security
source_filename: alienvault-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alienvault.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 21:03:36 2027 GMT\n  hsts: null\n- host: otx.alienvault.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 14:33:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: alienvault.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alienvault/security/alienvault-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Threat Intelligence
- Cybersecurity
- Open Threat Exchange
- Indicators of Compromise
- Threat Feeds
---
