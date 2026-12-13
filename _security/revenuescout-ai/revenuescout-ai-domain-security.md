---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: true
  domain: revenuescout.ai
  spf: true
hosts:
- cert_expires: Jan  2 18:34:53 2027 GMT
  host: revenuescout.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Revenue Scout MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Revenue Scout MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Revenue Scout MCP
provider_slug: revenuescout-ai
slug: revenuescout-ai-domain-security
source_filename: revenuescout-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: revenuescout.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 18:34:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: revenuescout.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/revenuescout-ai/security/revenuescout-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Sales
- Lead Generation
- Social Media
- Artificial Intelligence
- Software-as-a-Service
---
