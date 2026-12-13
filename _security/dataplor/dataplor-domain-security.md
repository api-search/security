---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: dataplor.com
  spf: true
hosts:
- cert_expires: Jan 19 22:19:33 2027 GMT
  host: www.dataplor.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dataplor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dataplor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dataplor
provider_slug: dataplor
slug: dataplor-domain-security
source_filename: dataplor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dataplor.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 22:19:33 2027 GMT\n  hsts: false\ndomains:\n- domain: dataplor.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dataplor/security/dataplor-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Location Data
- Artificial Intelligence
- GIS
- Real-Time
---
