---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: greaseboss.io
  spf: true
hosts:
- cert_expires: Feb 17 20:08:28 2027 GMT
  host: greaseboss.io
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GreaseBoss Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GreaseBoss, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GreaseBoss
provider_slug: greaseboss
slug: greaseboss-domain-security
source_filename: greaseboss-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: greaseboss.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 20:08:28 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: greaseboss.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/greaseboss/security/greaseboss-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Industrial IoT
- Lubrication Management
- Predictive Maintenance
- Mining
- Manufacturing
- Asset Management
---
