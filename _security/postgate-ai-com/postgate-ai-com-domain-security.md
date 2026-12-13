---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: postgate-ai.com
  spf: true
hosts:
- cert_expires: Jan 23 23:29:46 2027 GMT
  host: postgate-ai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Postgate AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Postgate AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Postgate AI
provider_slug: postgate-ai-com
slug: postgate-ai-com-domain-security
source_filename: postgate-ai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postgate-ai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 23:29:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: postgate-ai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postgate-ai-com/security/postgate-ai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Email
- Enterprise
- On-Premises
- Microsoft
---
