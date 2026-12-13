---
api_specs:
- filename: deskbird-openapi-generated.yml
  format: yaml
  label: Deskbird API
  slug: deskbird-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskbird/openapi/_ae-authored/deskbird-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: true
  domain: deskbird.com
  spf: true
hosts:
- cert_expires: Feb 24 11:41:33 2027 GMT
  host: www.deskbird.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Deskbird Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deskbird, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Deskbird
provider_slug: deskbird
slug: deskbird-domain-security
source_filename: deskbird-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.deskbird.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:41:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: deskbird.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deskbird/security/deskbird-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Workplace
- Booking
- Space Planning
- Hybrid Work
- Automation
---
