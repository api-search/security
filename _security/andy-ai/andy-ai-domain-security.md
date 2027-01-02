---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: with-andy.com
  spf: true
hosts:
- cert_expires: Feb 12 11:16:23 2027 GMT
  host: with-andy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Andy AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Andy AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Andy AI
provider_slug: andy-ai
slug: andy-ai-domain-security
source_filename: andy-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: with-andy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 11:16:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: with-andy.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/andy-ai/security/andy-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Home Care
- Artificial Intelligence
- Clinical Documentation
- Medical Coding
- Electronic Health Records
---
