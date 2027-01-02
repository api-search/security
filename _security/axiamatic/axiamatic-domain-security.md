---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: axiamatic.com
  spf: true
hosts:
- cert_expires: Feb 11 04:13:20 2027 GMT
  host: www.axiamatic.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 15 08:31:51 2027 GMT
  host: help.axiamatic.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Axiamatic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Axiamatic, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Axiamatic
provider_slug: axiamatic
slug: axiamatic-domain-security
source_filename: axiamatic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.axiamatic.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 04:13:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.axiamatic.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 08:31:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: axiamatic.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/axiamatic/security/axiamatic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Application
- Artificial Intelligence
- Enterprise Software
- Digital Transformation
- ERP Modernization
- AI Agents
---
