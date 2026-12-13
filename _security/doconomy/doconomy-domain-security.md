---
api_specs:
- filename: doconomy-impact-finance-openapi-generated.yml
  format: yaml
  label: Doconomy impact finance API
  slug: impact-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doconomy/openapi/_ae-authored/doconomy-impact-finance-openapi-generated.yml
- filename: doconomy-impact-transactions-openapi-generated.yml
  format: yaml
  label: Doconomy impact transactions API
  slug: impact-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doconomy/openapi/_ae-authored/doconomy-impact-transactions-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: doconomy.com
  spf: true
hosts:
- cert_expires: Jan 27 23:27:18 2027 GMT
  host: www.doconomy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Doconomy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Doconomy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Doconomy
provider_slug: doconomy
slug: doconomy-domain-security
source_filename: doconomy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.doconomy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:27:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: doconomy.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/doconomy/security/doconomy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Sustainability
- Climate
- Finance
- Sweden
- Company
---
