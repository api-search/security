---
api_specs:
- filename: propswot-com-gpt-api-openapi.yml
  format: yaml
  label: PropSWOT Gpt API
  slug: propswot-com-gpt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propswot-com/openapi/propswot-com-gpt-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: propswot.com
  spf: true
hosts:
- cert_expires: Jan 26 05:00:33 2027 GMT
  host: propswot.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PropSWOT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PropSWOT, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PropSWOT
provider_slug: propswot-com
slug: propswot-com-domain-security
source_filename: propswot-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: propswot.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 05:00:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: propswot.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/propswot-com/security/propswot-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Property Management
- Artificial Intelligence
- Automation
- Maintenance
- Software-as-a-Service
---
