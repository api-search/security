---
api_specs:
- filename: apipark-ai-models-api-openapi.yml
  format: yaml
  label: APIPark AI Models API
  slug: apipark-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apipark/openapi/apipark-ai-models-api-openapi.yml
- filename: apipark-services-api-openapi.yml
  format: yaml
  label: APIPark Services API
  slug: apipark-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apipark/openapi/apipark-services-api-openapi.yml
- filename: apipark-subscriptions-api-openapi.yml
  format: yaml
  label: APIPark Subscriptions API
  slug: apipark-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apipark/openapi/apipark-subscriptions-api-openapi.yml
- filename: apipark-teams-api-openapi.yml
  format: yaml
  label: APIPark Teams API
  slug: apipark-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apipark/openapi/apipark-teams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apipark.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 07:30:36 2027 GMT
  host: apipark.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 23 07:30:36 2027 GMT
  host: api.apipark.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: APIPark Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for APIPark, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: APIPark
provider_slug: apipark
slug: apipark-domain-security
source_filename: apipark-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apipark.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 07:30:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.apipark.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 07:30:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apipark.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apipark/security/apipark-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- AI Gateway
- API Gateway
- API Management
- Developer Portal
- LLM
- Open Source
---
