---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: true
  domain: mailprotector.com
  spf: true
hosts:
- cert_expires: Feb  7 01:44:57 2027 GMT
  host: mailprotector.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mailprotector Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mailprotector, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Mailprotector
provider_slug: mailprotector
slug: mailprotector-domain-security
source_filename: mailprotector-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mailprotector.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 01:44:57 2027 GMT\n  hsts: false\ndomains:\n- domain: mailprotector.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mailprotector/security/mailprotector-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Email Security
- Zero Trust
- Encryption
- Filtering
- DMARC
---
