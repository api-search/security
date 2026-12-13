---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: yext.com
  spf: true
hosts:
- cert_expires: Feb  2 03:24:42 2027 GMT
  host: www.yext.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Yext Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yext, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Yext
provider_slug: hearsaysocial
slug: hearsaysocial-domain-security
source_filename: hearsaysocial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.yext.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:24:42 2027 GMT\n  hsts: false\ndomains:\n- domain: yext.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hearsaysocial/security/hearsaysocial-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Marketing
- Artificial Intelligence
- Enterprise
- Customer Engagement
- Platform
---
