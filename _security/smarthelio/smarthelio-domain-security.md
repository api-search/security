---
api_specs:
- filename: smarthelio-admin-api-openapi.yml
  format: yaml
  label: SmartHelio Admin API
  slug: smarthelio-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-admin-api-openapi.yml
- filename: smarthelio-getagentcontext-api-openapi.yml
  format: yaml
  label: SmartHelio Get Agent Context API
  slug: smarthelio-getagentcontext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-getagentcontext-api-openapi.yml
- filename: smarthelio-health-api-openapi.yml
  format: yaml
  label: SmartHelio Health API
  slug: smarthelio-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-health-api-openapi.yml
- filename: smarthelio-llm-chat-api-openapi.yml
  format: yaml
  label: SmartHelio Llm Chat API
  slug: smarthelio-llm-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-llm-chat-api-openapi.yml
- filename: smarthelio-threads-api-openapi.yml
  format: yaml
  label: SmartHelio Threads API
  slug: smarthelio-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-threads-api-openapi.yml
- filename: smarthelio-updateagentcontext-api-openapi.yml
  format: yaml
  label: SmartHelio Update Agent Context API
  slug: smarthelio-updateagentcontext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-updateagentcontext-api-openapi.yml
- filename: smarthelio-usage-api-openapi.yml
  format: yaml
  label: SmartHelio Usage API
  slug: smarthelio-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smarthelio.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 25 20:55:10 2027 GMT
  host: www.smarthelio.com
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SmartHelio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SmartHelio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SmartHelio
provider_slug: smarthelio
slug: smarthelio-domain-security
source_filename: smarthelio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smarthelio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 20:55:10 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: smarthelio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smarthelio/security/smarthelio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Solar
- Energy
- Battery Storage
- Predictive Maintenance
- Artificial Intelligence
- Analytics
- Renewable Energy
---
