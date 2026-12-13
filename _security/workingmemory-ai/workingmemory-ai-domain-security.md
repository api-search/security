---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: workingmemory.ai
  spf: true
hosts:
- cert_expires: Jan 20 15:16:39 2027 GMT
  host: workingmemory.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Working Memory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Working Memory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Working Memory
provider_slug: workingmemory-ai
slug: workingmemory-ai-domain-security
source_filename: workingmemory-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: workingmemory.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 15:16:39 2027 GMT\n  hsts: false\ndomains:\n- domain: workingmemory.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workingmemory-ai/security/workingmemory-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Memory
- context capture
- Marketing Tools
- Privacy
- token savings
---
