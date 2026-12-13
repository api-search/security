---
api_specs:
- filename: pensionhunter-ai-tools-api-openapi.yml
  format: yaml
  label: PensionHunter Tools API
  slug: pensionhunter-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensionhunter-ai/openapi/pensionhunter-ai-tools-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pensionhunter.ai
  spf: true
hosts:
- cert_expires: Feb 15 13:11:45 2027 GMT
  host: pensionhunter.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PensionHunter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PensionHunter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PensionHunter
provider_slug: pensionhunter-ai
slug: pensionhunter-ai-domain-security
source_filename: pensionhunter-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pensionhunter.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 13:11:45 2027 GMT\n  hsts: false\ndomains:\n- domain: pensionhunter.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pensionhunter-ai/security/pensionhunter-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Pensions
- Expatriates
- Retirement
- Software-as-a-Service
---
