---
api_specs:
- filename: insightera-classification-api-openapi.yml
  format: yaml
  label: InsightEra Classification API
  slug: insightera-classification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insightera/openapi/insightera-classification-api-openapi.yml
- filename: insightera-nlp-api-openapi.yml
  format: yaml
  label: InsightEra Nlp API
  slug: insightera-nlp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insightera/openapi/insightera-nlp-api-openapi.yml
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
  domain: insightera.co.th
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
hosts:
- cert_expires: Feb 23 18:59:50 2027 GMT
  host: www.insightera.co.th
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  1 01:20:20 2027 GMT
  host: nlp.insightera.co.th
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: InsightEra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InsightEra, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: InsightEra
provider_slug: insightera
slug: insightera-domain-security
source_filename: insightera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.insightera.co.th\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 18:59:50 2027 GMT\n  hsts: false\n- host: nlp.insightera.co.th\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 01:20:20 2027 GMT\n  hsts: null\ndomains:\n- domain: insightera.co.th\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/insightera/security/insightera-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Marketing Technology
- Social Listening
- Data Analytics
- Customer Data Platform
- CRM
- Chatbots
- Social Media Management
- Natural Language Processing
- Artificial Intelligence
---
