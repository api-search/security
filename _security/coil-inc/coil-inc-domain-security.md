---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: trycoil.com
  spf: true
hosts:
- cert_expires: Mar  3 03:46:56 2027 GMT
  host: www.trycoil.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: coil inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for coil inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: coil inc.
provider_slug: coil-inc
slug: coil-inc-domain-security
source_filename: coil-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trycoil.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 03:46:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trycoil.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coil-inc/security/coil-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Interactive Stories
- Media Platform
- Subscription Service
- Creative Content
---
