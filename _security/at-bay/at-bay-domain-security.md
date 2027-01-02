---
api_specs:
- filename: at-bay-documents-api-openapi.yml
  format: yaml
  label: At-Bay Documents API
  slug: at-bay-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/at-bay/openapi/at-bay-documents-api-openapi.yml
- filename: at-bay-health-api-openapi.yml
  format: yaml
  label: At-Bay Health API
  slug: at-bay-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/at-bay/openapi/at-bay-health-api-openapi.yml
- filename: at-bay-policies-api-openapi.yml
  format: yaml
  label: At-Bay Policies API
  slug: at-bay-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/at-bay/openapi/at-bay-policies-api-openapi.yml
- filename: at-bay-quotes-api-openapi.yml
  format: yaml
  label: At-Bay Quotes API
  slug: at-bay-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/at-bay/openapi/at-bay-quotes-api-openapi.yml
- filename: at-bay-webhooks-api-openapi.yml
  format: yaml
  label: At-Bay Webhooks API
  slug: at-bay-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/at-bay/openapi/at-bay-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: at-bay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - globalsign
  - google
hosts:
- cert_expires: Mar 14 03:17:26 2027 GMT
  host: www.at-bay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 19:54:53 2027 GMT
  host: developers.at-bay.com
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
- cert_expires: Feb  8 11:41:41 2027 GMT
  host: api.at-bay.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: At-Bay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for At-Bay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: At-Bay
provider_slug: at-bay
slug: at-bay-domain-security
source_filename: at-bay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.at-bay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 03:17:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.at-bay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:54:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.at-bay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:41:41 2027 GMT\n  hsts: null\ndomains:\n- domain: at-bay.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/at-bay/security/at-bay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Insurance
- Cyber Insurance
- Insur Sec
- Insurtech
- Tech E&O
- Professional Liability
- MPL
- Managed Detection and Response
- MDR
- Security Monitoring
- Email Security
- Endpoint Security
- Incident Response
- Brokerage
- Quoting
- Bindings
- Policy Lifecycle
- Webhook
---
