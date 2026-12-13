---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: zdte.ai
  spf: true
hosts:
- cert_expires: Jan 20 08:37:22 2027 GMT
  host: zdte.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: zdte.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for zdte.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: zdte.ai
provider_slug: zdte-ai
slug: zdte-ai-domain-security
source_filename: zdte-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zdte.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 08:37:22 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: zdte.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zdte-ai/security/zdte-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Analytics
- Options
- Market Structure
- SPX
---
