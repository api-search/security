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
  domain: quid.com
  spf: true
hosts:
- cert_expires: Jan 28 17:56:21 2027 GMT
  host: www.quid.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Netbasequid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Netbasequid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Netbasequid
provider_slug: netbasequid
slug: netbasequid-domain-security
source_filename: netbasequid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.quid.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:56:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quid.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netbasequid/security/netbasequid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Consumer Intelligence
- Market Intelligence
- AI Platform
- Brand Monitoring
- Competitive Analysis
- Predictive Analytics
- Product Innovation
- Social Listening
---
