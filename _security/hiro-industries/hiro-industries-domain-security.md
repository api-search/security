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
  domain: hiroindustries.com
  spf: true
hosts:
- cert_expires: Feb 17 20:31:02 2027 GMT
  host: hiroindustries.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HIRO Industries Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HIRO Industries, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HIRO Industries
provider_slug: hiro-industries
slug: hiro-industries-domain-security
source_filename: hiro-industries-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hiroindustries.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 20:31:02 2027 GMT\n  hsts: false\ndomains:\n- domain: hiroindustries.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hiro-industries/security/hiro-industries-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Robotics
- Hardware
- Physical AI
- Machine Learning
- Python SDK
- Y Combinator
---
