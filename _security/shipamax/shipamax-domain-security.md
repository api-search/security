---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: true
  domain: shipamax.com
  spf: true
hosts:
- cert_expires: Jan 28 16:35:21 2027 GMT
  host: www.shipamax.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shipamax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shipamax, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Shipamax
provider_slug: shipamax
slug: shipamax-domain-security
source_filename: shipamax-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shipamax.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:35:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: shipamax.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shipamax/security/shipamax-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Logistics
- Supply Chain
- Freight
---
