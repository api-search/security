---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: true
  domain: machinerypartner.com
  spf: true
hosts:
- cert_expires: Feb 23 15:43:11 2027 GMT
  host: www.machinerypartner.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Machinery Partner Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Machinery Partner, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Machinery Partner
provider_slug: machinery-partner
slug: machinery-partner-domain-security
source_filename: machinery-partner-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.machinerypartner.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:43:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: machinerypartner.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/machinery-partner/security/machinery-partner-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Heavy Equipment
- Machinery
- Sales
- Services
- Financing
---
