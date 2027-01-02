---
api_specs:
- filename: sovos-configurations-api-openapi.yml
  format: yaml
  label: Sovos Configurations API
  slug: sovos-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovos/openapi/sovos-configurations-api-openapi.yml
- filename: sovos-documents-api-openapi.yml
  format: yaml
  label: Sovos Documents API
  slug: sovos-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovos/openapi/sovos-documents-api-openapi.yml
- filename: sovos-notifications-api-openapi.yml
  format: yaml
  label: Sovos Notifications API
  slug: sovos-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovos/openapi/sovos-notifications-api-openapi.yml
- filename: sovos-oauth-api-openapi.yml
  format: yaml
  label: Sovos OAuth API
  slug: sovos-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovos/openapi/sovos-oauth-api-openapi.yml
- filename: sovos-taxid-checks-api-openapi.yml
  format: yaml
  label: Sovos Taxid Checks API
  slug: sovos-taxid-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovos/openapi/sovos-taxid-checks-api-openapi.yml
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
  domain: sovos.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - google
  - postman
hosts:
- cert_expires: Mar  9 00:45:57 2027 GMT
  host: sovos.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 03:04:15 2027 GMT
  host: docs.sovos.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 18 18:47:30 2027 GMT
  host: api.sovos.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sovos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sovos, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sovos
provider_slug: sovos
slug: sovos-domain-security
source_filename: sovos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sovos.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 00:45:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sovos.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:04:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sovos.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 18:47:30 2027 GMT\n  hsts: null\ndomains:\n- domain: sovos.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/sovos/security/sovos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Tax
- Compliance
- Cloud
- Global
---
