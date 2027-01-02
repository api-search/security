---
description: ''
domains:
- caa:
  - sites.abacusai-cdn.net.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: cortexapro.ai
  spf: false
hosts:
- cert_expires: Mar  3 09:33:39 2027 GMT
  host: cortexapro.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CortexaPro AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CortexaPro AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: CortexaPro AI
provider_slug: cortexapro-ai
slug: cortexapro-ai-domain-security
source_filename: cortexapro-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cortexapro.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 09:33:39 2027 GMT\n  hsts: false\ndomains:\n- domain: cortexapro.ai\n  dnssec: true\n  caa:\n  - sites.abacusai-cdn.net.\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cortexapro-ai/security/cortexapro-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Software-as-a-Service
- Enterprise
- Automation
- AI Agents
- Platform
---
