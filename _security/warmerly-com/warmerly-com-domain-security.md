---
api_specs:
- filename: warmerly-com-openapi-generated.yml
  format: yaml
  label: Warmerly API
  slug: warmerly-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmerly-com/openapi/_ae-authored/warmerly-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: warmerly.com
  spf: true
hosts:
- cert_expires: Jan  4 13:32:56 2027 GMT
  host: warmerly.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Warmerly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Warmerly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Warmerly
provider_slug: warmerly-com
slug: warmerly-com-domain-security
source_filename: warmerly-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: warmerly.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 13:32:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: warmerly.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/warmerly-com/security/warmerly-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Warm-up
- Cold Outreach
- Deliverability
- Software-as-a-Service
- Marketing
---
