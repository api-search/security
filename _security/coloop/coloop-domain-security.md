---
api_specs:
- filename: coloop-openapi-generated.yml
  format: yaml
  label: CoLoop API
  slug: coloop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coloop/openapi/_ae-authored/coloop-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild ";"
  - 0 iodef "mailto:security@coloop.ai"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: coloop.ai
  spf: true
hosts:
- cert_expires: Feb 25 21:03:17 2027 GMT
  host: coloop.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CoLoop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CoLoop, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CoLoop
provider_slug: coloop
slug: coloop-domain-security
source_filename: coloop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coloop.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 21:03:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: coloop.ai\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \";\"\n  - 0 iodef \"mailto:security@coloop.ai\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coloop/security/coloop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Qualitative Research
- Data Analysis
- Software-as-a-Service
---
