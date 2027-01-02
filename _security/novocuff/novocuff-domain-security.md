---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: novocuff.com
  spf: true
hosts:
- cert_expires: Feb 12 11:20:03 2027 GMT
  host: www.novocuff.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Novocuff Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Novocuff, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Novocuff
provider_slug: novocuff
slug: novocuff-domain-security
source_filename: novocuff-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.novocuff.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 11:20:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: novocuff.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/novocuff/security/novocuff-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Medical Technology
- Pregnancy
- Medical Devices
- Health
- Innovation
---
