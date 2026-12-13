---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: knowledgework.com
  spf: true
hosts:
- cert_expires: Jan 15 01:59:46 2027 GMT
  host: knowledgework.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Knowledgework Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Knowledgework, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Knowledgework
provider_slug: knowledgework
slug: knowledgework-domain-security
source_filename: knowledgework-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: knowledgework.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 01:59:46 2027 GMT\n  hsts: false\ndomains:\n- domain: knowledgework.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/knowledgework/security/knowledgework-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Platform
- Japan
- Technology
---
