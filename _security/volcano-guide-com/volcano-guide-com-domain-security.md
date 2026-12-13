---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: volcano-guide.com
  spf: true
hosts:
- cert_expires: Feb 17 16:27:47 2027 GMT
  host: volcano-guide.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Volcano Guide Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Volcano Guide, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Volcano Guide
provider_slug: volcano-guide-com
slug: volcano-guide-com-domain-security
source_filename: volcano-guide-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: volcano-guide.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:27:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: volcano-guide.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/volcano-guide-com/security/volcano-guide-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Volcanoes
- Alert Levels
---
