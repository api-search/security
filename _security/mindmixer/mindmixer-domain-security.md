---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: mindmixer.com
  spf: true
hosts:
- cert_expires: Mar  3 07:59:01 2027 GMT
  host: mindmixer.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mindmixer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mindmixer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mindmixer
provider_slug: mindmixer
slug: mindmixer-domain-security
source_filename: mindmixer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mindmixer.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 07:59:01 2027 GMT\n  hsts: null\ndomains:\n- domain: mindmixer.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mindmixer/security/mindmixer-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Government
- Software-as-a-Service
- Social Media Management
- Engagement
- Archival
---
