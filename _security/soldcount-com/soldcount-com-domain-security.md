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
  domain: soldcount.com
  spf: true
hosts:
- cert_expires: Dec 29 11:54:10 2026 GMT
  host: soldcount.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SoldCount Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SoldCount, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SoldCount
provider_slug: soldcount-com
slug: soldcount-com-domain-security
source_filename: soldcount-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: soldcount.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 11:54:10 2026 GMT\n  hsts: false\ndomains:\n- domain: soldcount.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soldcount-com/security/soldcount-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Analytics
- TikTok
- E-Commerce
- Alerts
- Sales
---
