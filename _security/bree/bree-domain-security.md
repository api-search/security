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
  domain: trybree.com
  spf: true
hosts:
- cert_expires: Jan 27 00:55:18 2027 GMT
  host: www.trybree.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bree Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bree, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bree
provider_slug: bree
slug: bree-domain-security
source_filename: bree-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trybree.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 00:55:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trybree.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bree/security/bree-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Cash Advance
- Consumer Finance
- Canada
- Personal Finance
- Y Combinator
---
