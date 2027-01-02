---
api_specs:
- filename: wadifa-info-agenda-api-openapi.yml
  format: yaml
  label: Wadifa Info Agenda API
  slug: wadifa-info-agenda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wadifa-info/openapi/wadifa-info-agenda-api-openapi.yml
- filename: wadifa-info-concours-api-openapi.yml
  format: yaml
  label: Wadifa Info Concours API
  slug: wadifa-info-concours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wadifa-info/openapi/wadifa-info-concours-api-openapi.yml
- filename: wadifa-info-jours-feries-api-openapi.yml
  format: yaml
  label: Wadifa Info Jours Feries API
  slug: wadifa-info-jours-feries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wadifa-info/openapi/wadifa-info-jours-feries-api-openapi.yml
- filename: wadifa-info-salaires-api-openapi.yml
  format: yaml
  label: Wadifa Info Salaires API
  slug: wadifa-info-salaires-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wadifa-info/openapi/wadifa-info-salaires-api-openapi.yml
- filename: wadifa-info-vacances-scolaires-api-openapi.yml
  format: yaml
  label: Wadifa Info Vacances Scolaires API
  slug: wadifa-info-vacances-scolaires-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wadifa-info/openapi/wadifa-info-vacances-scolaires-api-openapi.yml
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
  domain: wadifa-info.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 03:24:14 2027 GMT
  host: www.wadifa-info.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wadifa Info Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wadifa Info, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wadifa Info
provider_slug: wadifa-info
slug: wadifa-info-domain-security
source_filename: wadifa-info-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wadifa-info.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 03:24:14 2027 GMT\n  hsts: null\ndomains:\n- domain: wadifa-info.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wadifa-info/security/wadifa-info-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Job
- Public Sector
- Morocco
- Open Data
- Salaries
- Government
---
