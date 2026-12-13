---
api_specs:
- filename: rentseek-ing-evidence-api-openapi.yml
  format: yaml
  label: RentSeek.ing Evidence API
  slug: rentseek-ing-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentseek-ing/openapi/rentseek-ing-evidence-api-openapi.yml
- filename: rentseek-ing-executive-compensation-api-openapi.yml
  format: yaml
  label: RentSeek.ing Executive Compensation API
  slug: rentseek-ing-executive-compensation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentseek-ing/openapi/rentseek-ing-executive-compensation-api-openapi.yml
- filename: rentseek-ing-feedback-api-openapi.yml
  format: yaml
  label: RentSeek.ing Feedback API
  slug: rentseek-ing-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentseek-ing/openapi/rentseek-ing-feedback-api-openapi.yml
- filename: rentseek-ing-material-changes-api-openapi.yml
  format: yaml
  label: RentSeek.ing Material Changes API
  slug: rentseek-ing-material-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentseek-ing/openapi/rentseek-ing-material-changes-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rentseek.ing
  spf: true
hosts:
- cert_expires: Jan 26 23:55:50 2027 GMT
  host: rentseek.ing
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RentSeek.ing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RentSeek.ing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RentSeek.ing
provider_slug: rentseek-ing
slug: rentseek-ing-domain-security
source_filename: rentseek-ing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rentseek.ing\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:55:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rentseek.ing\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rentseek-ing/security/rentseek-ing-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Executive Compensation
- SEC Filings
- Research
- Rankings
- Data
---
