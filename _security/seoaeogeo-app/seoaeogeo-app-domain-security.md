---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: seoaeogeo.app
  spf: true
hosts:
- cert_expires: Jan 14 12:19:27 2027 GMT
  host: seoaeogeo.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SEO·AEO·GEO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SEO·AEO·GEO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SEO·AEO·GEO
provider_slug: seoaeogeo-app
slug: seoaeogeo-app-domain-security
source_filename: seoaeogeo-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seoaeogeo.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 12:19:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: seoaeogeo.app\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seoaeogeo-app/security/seoaeogeo-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- SEO
- Artificial Intelligence
- Auditing
- Marketing
- Agency
---
