---
description: ''
domains:
- caa:
  - mantis-ai-osljb.ondigitalocean.app.
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: true
  domain: mantisai.io
  spf: false
hosts:
- cert_expires: Jan 16 20:51:29 2027 GMT
  host: mantisai.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mantisai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mantisai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Mantisai
provider_slug: mantisai
slug: mantisai-domain-security
source_filename: mantisai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mantisai.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 20:51:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mantisai.io\n  dnssec: true\n  caa:\n  - mantis-ai-osljb.ondigitalocean.app.\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mantisai/security/mantisai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Workflow Automation
- Prompt Engineering
- Tool Onboarding
- Custom Mini-Apps
- Business Automation
---
