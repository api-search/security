---
api_specs:
- filename: agentready-getingeniousai-com-openapi.yml
  format: yaml
  label: AgentReady API
  slug: agentready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentready-getingeniousai-com/openapi/agentready-getingeniousai-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: getingeniousai.com
  spf: true
hosts:
- cert_expires: Jan 19 21:56:34 2027 GMT
  host: agentready.getingeniousai.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 19 21:56:34 2027 GMT
  host: admt.getingeniousai.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 19 21:56:34 2027 GMT
  host: agentblock.getingeniousai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AgentReady Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentReady, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AgentReady
provider_slug: agentready-getingeniousai-com
slug: agentready-getingeniousai-com-domain-security
source_filename: agentready-getingeniousai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentready.getingeniousai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 21:56:34 2027 GMT\n  hsts: false\n- host: admt.getingeniousai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 21:56:34 2027 GMT\n  hsts: null\n- host: agentblock.getingeniousai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 21:56:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getingeniousai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentready-getingeniousai-com/security/agentready-getingeniousai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- E-Commerce
- Store
- Catalog
---
