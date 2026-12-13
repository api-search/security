---
description: ''
domains:
- caa:
  - 0 issue "awstrust.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: base64.ai
  spf: true
hosts:
- cert_expires: Jan 29 03:02:15 2027 GMT
  host: base64.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Base64.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Base64.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Base64.ai
provider_slug: base64-ai
slug: base64-ai-domain-security
source_filename: base64-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: base64.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 03:02:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: base64.ai\n  dnssec: true\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/base64-ai/security/base64-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Document Intelligence
- Enterprise
- Compliance
- Automation
---
