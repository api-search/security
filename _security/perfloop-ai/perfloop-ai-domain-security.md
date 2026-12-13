---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: perfloop.ai
  spf: true
hosts:
- cert_expires: Dec 26 13:37:26 2026 GMT
  host: perfloop.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Perfloop AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Perfloop AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Perfloop AI
provider_slug: perfloop-ai
slug: perfloop-ai-domain-security
source_filename: perfloop-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: perfloop.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 13:37:26 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: perfloop.ai\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perfloop-ai/security/perfloop-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Code Review
- Performance
- Security
- Automation
- Company
---
