---
api_specs:
- filename: pivotbank-app-meta-api-openapi.yml
  format: yaml
  label: PivotBank Meta API
  slug: pivotbank-app-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pivotbank-app/openapi/pivotbank-app-meta-api-openapi.yml
- filename: pivotbank-app-statements-api-openapi.yml
  format: yaml
  label: PivotBank Statements API
  slug: pivotbank-app-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pivotbank-app/openapi/pivotbank-app-statements-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pivotbank.app
  spf: true
hosts:
- cert_expires: Jan 16 19:07:33 2027 GMT
  host: pivotbank.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PivotBank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PivotBank, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PivotBank
provider_slug: pivotbank-app
slug: pivotbank-app-domain-security
source_filename: pivotbank-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pivotbank.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 19:07:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pivotbank.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pivotbank-app/security/pivotbank-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banking
- PDF Conversion
- Privacy
---
