---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: affogato.ai
  spf: true
hosts:
- cert_expires: Feb  3 12:59:35 2027 GMT
  host: affogato.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Affogato AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Affogato AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Affogato AI
provider_slug: affogato-ai
slug: affogato-ai-domain-security
source_filename: affogato-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: affogato.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:59:35 2027 GMT\n  hsts: false\ndomains:\n- domain: affogato.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/affogato-ai/security/affogato-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
