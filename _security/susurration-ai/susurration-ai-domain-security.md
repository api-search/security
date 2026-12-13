---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: susurration.ai
  spf: true
hosts:
- cert_expires: Jan 12 23:55:52 2027 GMT
  host: susurration.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Susurration Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Susurration, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Susurration
provider_slug: susurration-ai
slug: susurration-ai-domain-security
source_filename: susurration-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: susurration.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 23:55:52 2027 GMT\n  hsts: false\ndomains:\n- domain: susurration.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/susurration-ai/security/susurration-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Playground
- Experiment
- Privacy
- Open Access
---
