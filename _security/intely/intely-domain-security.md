---
api_specs:
- filename: intely-apps-api-openapi.yml
  format: yaml
  label: Intely Apps API
  slug: intely-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-apps-api-openapi.yml
- filename: intely-connect-api-openapi.yml
  format: yaml
  label: Intely Connect API
  slug: intely-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-connect-api-openapi.yml
- filename: intely-data-processor-api-openapi.yml
  format: yaml
  label: Intely Data Processor API
  slug: intely-data-processor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-data-processor-api-openapi.yml
- filename: intely-forms-api-openapi.yml
  format: yaml
  label: Intely Forms API
  slug: intely-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-forms-api-openapi.yml
- filename: intely-identity-management-api-openapi.yml
  format: yaml
  label: Intely Identity Management API
  slug: intely-identity-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-identity-management-api-openapi.yml
- filename: intely-rosetta-api-openapi.yml
  format: yaml
  label: Intely Rosetta API
  slug: intely-rosetta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-rosetta-api-openapi.yml
- filename: intely-storage-api-openapi.yml
  format: yaml
  label: Intely Storage API
  slug: intely-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-storage-api-openapi.yml
- filename: intely-webhooks-api-openapi.yml
  format: yaml
  label: Intely Webhooks API
  slug: intely-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-webhooks-api-openapi.yml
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
  domain: intely.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - stripe
hosts:
- cert_expires: Feb 11 08:03:37 2027 GMT
  host: intely.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 01:30:24 2027 GMT
  host: documentation.intely.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 15:38:07 2027 GMT
  host: api.intely.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Intely Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Intely, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Intely
provider_slug: intely
slug: intely-domain-security
source_filename: intely-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: intely.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 08:03:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: documentation.intely.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 01:30:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.intely.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 15:38:07 2027 GMT\n  hsts: null\ndomains:\n- domain: intely.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intely/security/intely-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Low-Code
- Automation
- API Platform
- Enterprise
---
