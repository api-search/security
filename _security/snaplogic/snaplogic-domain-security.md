---
api_specs:
- filename: snaplogic-asset-management-api-openapi.yml
  format: yaml
  label: SnapLogic Asset Management API
  slug: snaplogic-asset-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplogic/openapi/snaplogic-asset-management-api-openapi.yml
- filename: snaplogic-runtime-api-openapi.yml
  format: yaml
  label: SnapLogic Runtime API
  slug: snaplogic-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplogic/openapi/snaplogic-runtime-api-openapi.yml
- filename: snaplogic-tasks-api-openapi.yml
  format: yaml
  label: SnapLogic Tasks API
  slug: snaplogic-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplogic/openapi/snaplogic-tasks-api-openapi.yml
- filename: snaplogic-users-and-groups-api-openapi.yml
  format: yaml
  label: SnapLogic Users and Groups API
  slug: snaplogic-users-and-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplogic/openapi/snaplogic-users-and-groups-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "godaddy.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: snaplogic.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
  - openai
hosts:
- cert_expires: Jan 21 08:53:37 2027 GMT
  host: www.snaplogic.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 01:42:18 2027 GMT
  host: developer.snaplogic.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 02:28:58 2027 GMT
  host: docs.snaplogic.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SnapLogic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SnapLogic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SnapLogic
provider_slug: snaplogic
slug: snaplogic-domain-security
source_filename: snaplogic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.snaplogic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 08:53:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.snaplogic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 01:42:18 2027 GMT\n  hsts: false\n- host: docs.snaplogic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 02:28:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: snaplogic.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - openai\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snaplogic/security/snaplogic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- API Management
- Automation
- Data Integration
- Integration
- iPaaS
- Management
---
