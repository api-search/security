---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: arlynaccess.ai
  spf: true
hosts:
- cert_expires: Feb 28 14:46:50 2027 GMT
  host: arlynaccess.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Arlyn AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arlyn AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Arlyn AI
provider_slug: arlyn-ai
slug: arlyn-ai-domain-security
source_filename: arlyn-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arlynaccess.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 14:46:50 2027 GMT\n  hsts: false\ndomains:\n- domain: arlynaccess.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arlyn-ai/security/arlyn-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Life Sciences
- Market Access
- Payer Policy
- Healthcare Data
- Pharmaceuticals
- Artificial Intelligence
---
