---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sporo.no
  spf: true
hosts:
- cert_expires: Dec 31 12:18:56 2026 GMT
  host: sporo.no
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sporo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sporo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sporo
provider_slug: sporo-no
slug: sporo-no-domain-security
source_filename: sporo-no-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sporo.no\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 12:18:56 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sporo.no\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sporo-no/security/sporo-no-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Accounting
- Finance
- Norway
- Software-as-a-Service
- Small Business
---
