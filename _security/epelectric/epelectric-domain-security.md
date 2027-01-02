---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: epelectric.com
  spf: true
hosts:
- cert_expires: Feb  7 19:23:24 2027 GMT
  host: epelectric.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: El Paso Electric Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for El Paso Electric, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: El Paso Electric
provider_slug: epelectric
slug: epelectric-domain-security
source_filename: epelectric-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: epelectric.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  7 19:23:24 2027 GMT\n  hsts: null\ndomains:\n- domain: epelectric.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/epelectric/security/epelectric-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Energy
- Utility
- Electricity
- Texas
- New Mexico
- Company
---
