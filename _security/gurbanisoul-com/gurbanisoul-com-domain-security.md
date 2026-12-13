---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: gurbanisoul.com
  spf: true
hosts:
- cert_expires: Feb 20 03:18:10 2027 GMT
  host: gurbanisoul.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gurbani Soul (Hukamnama API) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gurbani Soul (Hukamnama API), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gurbani Soul (Hukamnama API)
provider_slug: gurbanisoul-com
slug: gurbanisoul-com-domain-security
source_filename: gurbanisoul-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gurbanisoul.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 03:18:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gurbanisoul.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gurbanisoul-com/security/gurbanisoul-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sikhism
- Religion
- Scripture
---
