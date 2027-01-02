---
api_specs:
- filename: sybase-backups-api-openapi.yml
  format: yaml
  label: Sybase Backups API
  slug: sybase-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybase/openapi/sybase-backups-api-openapi.yml
- filename: sybase-configuration-api-openapi.yml
  format: yaml
  label: Sybase Configuration API
  slug: sybase-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybase/openapi/sybase-configuration-api-openapi.yml
- filename: sybase-databases-api-openapi.yml
  format: yaml
  label: Sybase Databases API
  slug: sybase-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybase/openapi/sybase-databases-api-openapi.yml
- filename: sybase-devices-api-openapi.yml
  format: yaml
  label: Sybase Devices API
  slug: sybase-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybase/openapi/sybase-devices-api-openapi.yml
- filename: sybase-performance-api-openapi.yml
  format: yaml
  label: Sybase Performance API
  slug: sybase-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybase/openapi/sybase-performance-api-openapi.yml
- filename: sybase-servers-api-openapi.yml
  format: yaml
  label: Sybase Servers API
  slug: sybase-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybase/openapi/sybase-servers-api-openapi.yml
- filename: sybase-users-api-openapi.yml
  format: yaml
  label: Sybase Users API
  slug: sybase-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybase/openapi/sybase-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sap.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Jun  1 23:59:59 2027 GMT
  host: www.sap.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: help.sap.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sybase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sybase, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sybase
provider_slug: sybase
slug: sybase-domain-security
source_filename: sybase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 23:59:59 2027 GMT\n  hsts: null\n- host: help.sap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sap.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sybase/security/sybase-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- Enterprise
- SAP
- SQL
---
