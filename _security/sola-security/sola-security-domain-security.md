---
api_specs:
- filename: sola-security-discovery-api-openapi.yml
  format: yaml
  label: Sola Security Discovery API
  slug: sola-security-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sola-security/openapi/sola-security-discovery-api-openapi.yml
- filename: sola-security-markdown-api-openapi.yml
  format: yaml
  label: Sola Security Markdown API
  slug: sola-security-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sola-security/openapi/sola-security-markdown-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sola.security
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 12 22:26:34 2027 GMT
  host: sola.security
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sola Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sola Security, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sola Security
provider_slug: sola-security
slug: sola-security-domain-security
source_filename: sola-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sola.security\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:26:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sola.security\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sola-security/security/sola-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- Artificial Intelligence
- Autonomous
- Platform
- Cybersecurity
---
