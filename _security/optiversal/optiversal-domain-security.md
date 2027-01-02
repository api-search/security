---
api_specs:
- filename: optiversal-data-api-openapi.yml
  format: yaml
  label: Optiversal Data API
  slug: optiversal-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optiversal/openapi/optiversal-data-api-openapi.yml
- filename: optiversal-links-api-openapi.yml
  format: yaml
  label: Optiversal Links API
  slug: optiversal-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optiversal/openapi/optiversal-links-api-openapi.yml
- filename: optiversal-pages-api-openapi.yml
  format: yaml
  label: Optiversal Pages API
  slug: optiversal-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optiversal/openapi/optiversal-pages-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: optiversal.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 09:59:48 2027 GMT
  host: optiversal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Optiversal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Optiversal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Optiversal
provider_slug: optiversal
slug: optiversal-domain-security
source_filename: optiversal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: optiversal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:59:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: optiversal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/optiversal/security/optiversal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Search
- Retail
- E-Commerce
- Product Enrichment
- Company
---
