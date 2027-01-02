---
api_specs:
- filename: leadboxer-com-credit-management-api-openapi.yml
  format: yaml
  label: leadboxer-com Credit Management API
  slug: leadboxer-com-credit-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadboxer-com/openapi/leadboxer-com-credit-management-api-openapi.yml
- filename: leadboxer-com-custom-tracking-domains-api-openapi.yml
  format: yaml
  label: leadboxer-com Custom Tracking Domains API
  slug: leadboxer-com-custom-tracking-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadboxer-com/openapi/leadboxer-com-custom-tracking-domains-api-openapi.yml
- filename: leadboxer-com-dataset-management-api-openapi.yml
  format: yaml
  label: leadboxer-com Dataset Management API
  slug: leadboxer-com-dataset-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadboxer-com/openapi/leadboxer-com-dataset-management-api-openapi.yml
- filename: leadboxer-com-leadoperation-api-openapi.yml
  format: yaml
  label: leadboxer-com Lead Operation API
  slug: leadboxer-com-leadoperation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadboxer-com/openapi/leadboxer-com-leadoperation-api-openapi.yml
- filename: leadboxer-com-leads-api-openapi.yml
  format: yaml
  label: leadboxer-com Leads API
  slug: leadboxer-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadboxer-com/openapi/leadboxer-com-leads-api-openapi.yml
- filename: leadboxer-com-log-api-openapi.yml
  format: yaml
  label: leadboxer-com Log API
  slug: leadboxer-com-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadboxer-com/openapi/leadboxer-com-log-api-openapi.yml
- filename: leadboxer-com-lookup-api-api-openapi.yml
  format: yaml
  label: leadboxer-com Lookup API
  slug: leadboxer-com-lookup-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadboxer-com/openapi/leadboxer-com-lookup-api-api-openapi.yml
- filename: leadboxer-com-segment-preference-api-openapi.yml
  format: yaml
  label: leadboxer-com Segment Preference API
  slug: leadboxer-com-segment-preference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadboxer-com/openapi/leadboxer-com-segment-preference-api-openapi.yml
- filename: leadboxer-com-segments-api-openapi.yml
  format: yaml
  label: leadboxer-com Segments API
  slug: leadboxer-com-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadboxer-com/openapi/leadboxer-com-segments-api-openapi.yml
- filename: leadboxer-com-track-api-api-openapi.yml
  format: yaml
  label: leadboxer-com Track API
  slug: leadboxer-com-track-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadboxer-com/openapi/leadboxer-com-track-api-api-openapi.yml
- filename: leadboxer-com-user-management-api-openapi.yml
  format: yaml
  label: leadboxer-com User Management API
  slug: leadboxer-com-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadboxer-com/openapi/leadboxer-com-user-management-api-openapi.yml
- filename: leadboxer-com-userdatasets-api-openapi.yml
  format: yaml
  label: leadboxer-com User Datasets API
  slug: leadboxer-com-userdatasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadboxer-com/openapi/leadboxer-com-userdatasets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: leadboxer.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - hubspot
hosts:
- cert_expires: Feb 18 10:31:18 2027 GMT
  host: leadboxer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 22:09:25 2027 GMT
  host: developers.leadboxer.com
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
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: api.leadboxer.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: leadboxer-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for leadboxer-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: leadboxer-com
provider_slug: leadboxer-com
slug: leadboxer-com-domain-security
source_filename: leadboxer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leadboxer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:31:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.leadboxer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 22:09:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.leadboxer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: leadboxer.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leadboxer-com/security/leadboxer-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- B2B
- Lead Enrichment
- Marketing
- Data
---
