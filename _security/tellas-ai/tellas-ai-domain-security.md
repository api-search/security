---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tellas.ai
  spf: true
hosts:
- cert_expires: Jan 28 07:39:50 2027 GMT
  host: tellas.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tellas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tellas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Tellas
provider_slug: tellas-ai
slug: tellas-ai-domain-security
source_filename: tellas-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tellas.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 07:39:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tellas.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tellas-ai/security/tellas-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Finance
- Banking
- Data Analytics
- Market Intelligence
- Community Banks
---
