---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: endeavorco.com
  spf: true
hosts:
- cert_expires: Feb 18 14:55:41 2027 GMT
  host: endeavorco.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Endeavor Group Holdings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Endeavor Group Holdings, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Endeavor Group Holdings
provider_slug: endeavorco-com
slug: endeavorco-com-domain-security
source_filename: endeavorco-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: endeavorco.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 14:55:41 2027 GMT\n  hsts: null\ndomains:\n- domain: endeavorco.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/endeavorco-com/security/endeavorco-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Entertainment
- Talent Representation
- Brand Licensing
- Media
- Content Production
---
