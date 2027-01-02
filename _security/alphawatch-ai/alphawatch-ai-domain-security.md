---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: alphawatch.ai
  spf: true
hosts:
- cert_expires: Feb 24 02:43:44 2027 GMT
  host: www.alphawatch.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Alphawatch AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alphawatch AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Alphawatch AI
provider_slug: alphawatch-ai
slug: alphawatch-ai-domain-security
source_filename: alphawatch-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.alphawatch.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 02:43:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: alphawatch.ai\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alphawatch-ai/security/alphawatch-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Data Enrichment
- Web Data
- Financial Research
- Generative AI
- Y Combinator
---
