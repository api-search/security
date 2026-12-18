---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: joinpana.com
  spf: true
hosts:
- cert_expires: Feb 14 13:58:55 2027 GMT
  host: joinpana.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pana Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pana, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Pana
provider_slug: holapana-com
slug: holapana-com-domain-security
source_filename: holapana-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: joinpana.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 13:58:55 2027 GMT\n  hsts: false\ndomains:\n- domain: joinpana.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/holapana-com/security/holapana-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Fintech
- Payments
- Cross-Border Payments
- Remittances
- Banking
- Latin America
- Stablecoins
---
