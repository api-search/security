---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: realastat.ai
  spf: false
hosts:
- cert_expires: Dec 22 06:31:59 2026 GMT
  host: realastat.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: realastat-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for realastat-ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: realastat-ai
provider_slug: realastat-ai
slug: realastat-ai-domain-security
source_filename: realastat-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: realastat.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 22 06:31:59 2026 GMT\n  hsts: null\ndomains:\n- domain: realastat.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/realastat-ai/security/realastat-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
