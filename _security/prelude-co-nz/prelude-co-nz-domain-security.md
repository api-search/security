---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: prelude.co.nz
  spf: true
hosts:
- cert_expires: Jan 11 19:52:13 2027 GMT
  host: prelude.co.nz
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prelude Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prelude, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Prelude
provider_slug: prelude-co-nz
slug: prelude-co-nz-domain-security
source_filename: prelude-co-nz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prelude.co.nz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 19:52:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: prelude.co.nz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prelude-co-nz/security/prelude-co-nz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- Rentals
- Education
- New Zealand
- Instruments
---
