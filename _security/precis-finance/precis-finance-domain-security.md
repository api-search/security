---
api_specs:
- filename: precis-finance-openapi-generated.yml
  format: yaml
  label: Précis API
  slug: precis-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precis-finance/openapi/_ae-authored/precis-finance-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: precis.finance
  spf: true
hosts:
- cert_expires: Dec 24 15:40:46 2026 GMT
  host: precis.finance
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Précis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Précis, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Précis
provider_slug: precis-finance
slug: precis-finance-domain-security
source_filename: precis-finance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: precis.finance\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 15:40:46 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: precis.finance\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/precis-finance/security/precis-finance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- FP&A
- Artificial Intelligence
- Analytics
- Platform
---
