---
api_specs:
- filename: plasma-openapi-generated.yml
  format: yaml
  label: Plasma API
  slug: plasma-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plasma/openapi/_ae-authored/plasma-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: plasma.org
  spf: true
hosts:
- cert_expires: Feb 27 19:06:49 2027 GMT
  host: plasma.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Plasma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plasma, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Plasma
provider_slug: plasma
slug: plasma-domain-security
source_filename: plasma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plasma.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 19:06:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: plasma.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plasma/security/plasma-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Neobank
- Stablecoins
- Payments
- Cryptocurrency
---
