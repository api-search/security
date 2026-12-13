---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: starsinger.ai
  spf: true
hosts:
- cert_expires: Feb 20 05:48:49 2027 GMT
  host: starsinger.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Star Singer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Star Singer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Star Singer
provider_slug: starsinger-ai
slug: starsinger-ai-domain-security
source_filename: starsinger-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: starsinger.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 05:48:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: starsinger.ai\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/starsinger-ai/security/starsinger-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- Artificial Intelligence
- Generation
- Streaming
- Platform
---
