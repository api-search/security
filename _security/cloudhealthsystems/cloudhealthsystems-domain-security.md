---
api_specs:
- filename: cloudhealthsystems-aws-accounts-api-openapi.yml
  format: yaml
  label: Cloudhealthsystems Aws Accounts API
  slug: cloudhealthsystems-aws-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudhealthsystems/openapi/cloudhealthsystems-aws-accounts-api-openapi.yml
- filename: cloudhealthsystems-cloudhealthsystems-api-api-openapi.yml
  format: yaml
  label: Cloudhealthsystems Cloudhealthsystems API
  slug: cloudhealthsystems-cloudhealthsystems-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudhealthsystems/openapi/cloudhealthsystems-cloudhealthsystems-api-api-openapi.yml
- filename: cloudhealthsystems-olap-reports-api-openapi.yml
  format: yaml
  label: Cloudhealthsystems Olap Reports API
  slug: cloudhealthsystems-olap-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudhealthsystems/openapi/cloudhealthsystems-olap-reports-api-openapi.yml
- filename: cloudhealthsystems-perspective-schemas-api-openapi.yml
  format: yaml
  label: Cloudhealthsystems Perspective Schemas API
  slug: cloudhealthsystems-perspective-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudhealthsystems/openapi/cloudhealthsystems-perspective-schemas-api-openapi.yml
- filename: cloudhealthsystems-rest-api-openapi.yml
  format: yaml
  label: Cloudhealthsystems Rest API
  slug: cloudhealthsystems-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudhealthsystems/openapi/cloudhealthsystems-rest-api-openapi.yml
- filename: cloudhealthsystems-sso-api-openapi.yml
  format: yaml
  label: Cloudhealthsystems SSO API
  slug: cloudhealthsystems-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudhealthsystems/openapi/cloudhealthsystems-sso-api-openapi.yml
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
  domain: cloudhealthtech.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: May  5 23:59:59 2027 GMT
  host: apps.cloudhealthtech.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May  5 23:59:59 2027 GMT
  host: chapi.cloudhealthtech.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cloudhealthsystems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloudhealthsystems, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cloudhealthsystems
provider_slug: cloudhealthsystems
slug: cloudhealthsystems-domain-security
source_filename: cloudhealthsystems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apps.cloudhealthtech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: chapi.cloudhealthtech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cloudhealthtech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudhealthsystems/security/cloudhealthsystems-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Cloud
- Financial Management
- Multi-Cloud
- Cost Optimization
- Governance
---
