---
api_specs:
- filename: xano-api-groups-api-openapi.yml
  format: yaml
  label: Xano API Groups API
  slug: xano-api-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xano/openapi/xano-api-groups-api-openapi.yml
- filename: xano-auth-api-openapi.yml
  format: yaml
  label: Xano Auth API
  slug: xano-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xano/openapi/xano-auth-api-openapi.yml
- filename: xano-content-api-openapi.yml
  format: yaml
  label: Xano Content API
  slug: xano-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xano/openapi/xano-content-api-openapi.yml
- filename: xano-files-api-openapi.yml
  format: yaml
  label: Xano Files API
  slug: xano-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xano/openapi/xano-files-api-openapi.yml
- filename: xano-tables-api-openapi.yml
  format: yaml
  label: Xano Tables API
  slug: xano-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xano/openapi/xano-tables-api-openapi.yml
- filename: xano-workspace-api-openapi.yml
  format: yaml
  label: Xano Workspace API
  slug: xano-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xano/openapi/xano-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xano.com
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
  - stripe
hosts:
- cert_expires: Feb 11 07:52:57 2027 GMT
  host: www.xano.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 15:32:54 2027 GMT
  host: docs.xano.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Xano Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xano, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Xano
provider_slug: xano
slug: xano-domain-security
source_filename: xano-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.xano.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 07:52:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.xano.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 15:32:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: xano.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xano/security/xano-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- No-Code
- Backend-as-a-Service
- API Builder
- Database
- Serverless
---
