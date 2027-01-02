---
api_specs:
- filename: agentifizierung-de-a2a-api-openapi.yml
  format: yaml
  label: Agentifizierung A2a API
  slug: agentifizierung-de-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentifizierung-de/openapi/agentifizierung-de-a2a-api-openapi.yml
- filename: agentifizierung-de-index-md-api-openapi.yml
  format: yaml
  label: Agentifizierung Index.md API
  slug: agentifizierung-de-index-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentifizierung-de/openapi/agentifizierung-de-index-md-api-openapi.yml
- filename: agentifizierung-de-llms-full-txt-api-openapi.yml
  format: yaml
  label: Agentifizierung Llms Full.txt API
  slug: agentifizierung-de-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentifizierung-de/openapi/agentifizierung-de-llms-full-txt-api-openapi.yml
- filename: agentifizierung-de-llms-txt-api-openapi.yml
  format: yaml
  label: Agentifizierung Llms.txt API
  slug: agentifizierung-de-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentifizierung-de/openapi/agentifizierung-de-llms-txt-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agentifizierung.de
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 14:06:14 2027 GMT
  host: www.agentifizierung.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Agentifizierung Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agentifizierung, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Agentifizierung
provider_slug: agentifizierung-de
slug: agentifizierung-de-domain-security
source_filename: agentifizierung-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.agentifizierung.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:06:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: agentifizierung.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentifizierung-de/security/agentifizierung-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Machine Learning
- Automation
- Digital Transformation
- Business
---
