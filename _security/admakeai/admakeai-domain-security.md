---
api_specs:
- filename: admakeai-openapi.yml
  format: yaml
  label: AdMakeAI REST API
  slug: admakeai-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/admakeai/openapi/admakeai-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: admakeai.com
  spf: true
hosts:
- cert_expires: Feb 16 19:19:46 2027 GMT
  host: www.admakeai.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 16 19:19:46 2027 GMT
  host: admakeai.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AdMakeAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AdMakeAI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AdMakeAI
provider_slug: admakeai
slug: admakeai-domain-security
source_filename: admakeai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.admakeai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 19:19:46 2027 GMT\n  hsts: false\n- host: admakeai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 19:19:46 2027 GMT\n  hsts: false\ndomains:\n- domain: admakeai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/admakeai/security/admakeai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Advertising
- Marketing
- AdTech
- Generative AI
- Image Generation
- Video Generation
- Meta Ads
- Competitive Intelligence
- MCP
- Agents
- Agent Skills
---
