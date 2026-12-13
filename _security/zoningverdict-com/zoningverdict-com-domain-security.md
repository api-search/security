---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zoningverdict.com
  spf: false
hosts:
- cert_expires: Jan  8 18:59:31 2027 GMT
  host: zoningverdict.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ZoningVerdict Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZoningVerdict, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: ZoningVerdict
provider_slug: zoningverdict-com
slug: zoningverdict-com-domain-security
source_filename: zoningverdict-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zoningverdict.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 18:59:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zoningverdict.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoningverdict-com/security/zoningverdict-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Zoning
- Real Estate
- Planning
- Data
---
