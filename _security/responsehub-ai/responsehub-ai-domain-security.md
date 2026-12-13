---
api_specs:
- filename: responsehub-ai-openapi-generated.yml
  format: yaml
  label: ResponseHub API
  slug: responsehub-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/responsehub-ai/openapi/_ae-authored/responsehub-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: responsehub.ai
  spf: true
hosts:
- cert_expires: Feb 19 15:27:52 2027 GMT
  host: responsehub.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ResponseHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ResponseHub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ResponseHub
provider_slug: responsehub-ai
slug: responsehub-ai-domain-security
source_filename: responsehub-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: responsehub.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 15:27:52 2027 GMT\n  hsts: false\ndomains:\n- domain: responsehub.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/responsehub-ai/security/responsehub-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Security
- Automation
- Artificial Intelligence
- Questionnaire
- Software-as-a-Service
---
