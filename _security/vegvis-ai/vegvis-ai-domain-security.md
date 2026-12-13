---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: vegvis.ai
  spf: true
hosts:
- cert_expires: Jan  1 09:42:32 2027 GMT
  host: vegvis.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VegvisAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VegvisAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: VegvisAI
provider_slug: vegvis-ai
slug: vegvis-ai-domain-security
source_filename: vegvis-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vegvis.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 09:42:32 2027 GMT\n  hsts: false\ndomains:\n- domain: vegvis.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vegvis-ai/security/vegvis-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Open Source
- Schema.org
- AI Integration
- Public Services
---
