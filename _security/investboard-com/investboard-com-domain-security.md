---
api_specs:
- filename: investboard-com-calculators-api-openapi.yml
  format: yaml
  label: Investboard Public Calculator API
  slug: calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investboard-com/openapi/investboard-com-calculators-api-openapi.yml
- filename: investboard-com-portfolio-analysis-api-openapi.yml
  format: yaml
  label: Investboard Public Portfolio Analysis API
  slug: portfolio-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investboard-com/openapi/investboard-com-portfolio-analysis-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: investboard.com
  spf: true
hosts:
- cert_expires: Feb 27 20:53:58 2027 GMT
  host: investboard.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 27 14:36:41 2027 GMT
  host: app.investboard.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Investboard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Investboard, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Investboard
provider_slug: investboard-com
slug: investboard-com-domain-security
source_filename: investboard-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: investboard.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 20:53:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.investboard.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 14:36:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: investboard.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/investboard-com/security/investboard-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Portfolio
- Finance
- Investment
---
