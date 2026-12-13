---
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: scenef.com
  spf: true
hosts:
- cert_expires: Jan  4 07:14:15 2027 GMT
  host: scenef.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SceneF Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SceneF, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SceneF
provider_slug: scenef-com
slug: scenef-com-domain-security
source_filename: scenef-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scenef.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 07:14:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: scenef.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scenef-com/security/scenef-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Movie
- Showtimes
- Entertainment
- Data Aggregation
- US
---
