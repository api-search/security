---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: shipaso.com
  spf: true
hosts:
- cert_expires: Jan  8 01:48:06 2027 GMT
  host: shipaso.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ShipASO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShipASO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ShipASO
provider_slug: shipaso-com
slug: shipaso-com-domain-security
source_filename: shipaso-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shipaso.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 01:48:06 2027 GMT\n  hsts: false\ndomains:\n- domain: shipaso.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shipaso-com/security/shipaso-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- ASO
- App Store
- Google Play
- Automation
- SEO
- Company
---
