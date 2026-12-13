---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: quillm.ai
  spf: true
hosts:
- cert_expires: Dec 29 16:18:36 2026 GMT
  host: quillm.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quillm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quillm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Quillm
provider_slug: quillm-ai
slug: quillm-ai-domain-security
source_filename: quillm-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quillm.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 16:18:36 2026 GMT\n  hsts: false\ndomains:\n- domain: quillm.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quillm-ai/security/quillm-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Collaboration
- Dashboards
- Workspace
- LLM
---
