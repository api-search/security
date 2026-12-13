---
api_specs:
- filename: revup-com-openapi-generated.yml
  format: yaml
  label: Revup API
  slug: revup-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revup-com/openapi/_ae-authored/revup-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: revup.com
  spf: true
hosts:
- cert_expires: Feb 18 13:06:54 2027 GMT
  host: revup.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Revup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Revup, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Revup
provider_slug: revup-com
slug: revup-com-domain-security
source_filename: revup-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: revup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 13:06:54 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: revup.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/revup-com/security/revup-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Promotion
- Marketing
- Sweepstakes
- Customer Intelligence
- Software
---
