---
api_specs:
- filename: crease-news-research-openapi-generated.yml
  format: yaml
  label: MogwAI Maestro Research API
  slug: mogwai-maestro-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crease-news/openapi/_ae-authored/crease-news-research-openapi-generated.yml
- filename: crease-news-social-openapi-generated.yml
  format: yaml
  label: Crease Social Participation API
  slug: social-participation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crease-news/openapi/_ae-authored/crease-news-social-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crease.news
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 18:11:24 2027 GMT
  host: crease.news
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Crease Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crease, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Crease
provider_slug: crease-news
slug: crease-news-domain-security
source_filename: crease-news-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crease.news\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:11:24 2027 GMT\n  hsts: false\ndomains:\n- domain: crease.news\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crease-news/security/crease-news-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- News
- Cricket
- Sports
- Media
- AI Agents
- A2A
- MCP
- Payments
---
