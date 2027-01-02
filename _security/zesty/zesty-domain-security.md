---
api_specs:
- filename: zesty-instances-api-openapi.yml
  format: yaml
  label: Zesty Instances API
  slug: instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zesty/openapi/zesty-instances-api-openapi.yml
- filename: zesty-apps-api-openapi.yml
  format: yaml
  label: Zesty Apps API
  slug: zesty-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zesty/openapi/zesty-apps-api-openapi.yml
- filename: zesty-authentication-api-openapi.yml
  format: yaml
  label: Zesty Authentication API
  slug: zesty-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zesty/openapi/zesty-authentication-api-openapi.yml
- filename: zesty-bins-api-openapi.yml
  format: yaml
  label: Zesty Bins API
  slug: zesty-bins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zesty/openapi/zesty-bins-api-openapi.yml
- filename: zesty-files-api-openapi.yml
  format: yaml
  label: Zesty Files API
  slug: zesty-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zesty/openapi/zesty-files-api-openapi.yml
- filename: zesty-groups-api-openapi.yml
  format: yaml
  label: Zesty Groups API
  slug: zesty-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zesty/openapi/zesty-groups-api-openapi.yml
- filename: zesty-password-api-openapi.yml
  format: yaml
  label: Zesty Password API
  slug: zesty-password-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zesty/openapi/zesty-password-api-openapi.yml
- filename: zesty-resolver-api-openapi.yml
  format: yaml
  label: Zesty Resolver API
  slug: zesty-resolver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zesty/openapi/zesty-resolver-api-openapi.yml
- filename: zesty-roles-api-openapi.yml
  format: yaml
  label: Zesty Roles API
  slug: zesty-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zesty/openapi/zesty-roles-api-openapi.yml
- filename: zesty-teams-api-openapi.yml
  format: yaml
  label: Zesty Teams API
  slug: zesty-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zesty/openapi/zesty-teams-api-openapi.yml
- filename: zesty-tokens-api-openapi.yml
  format: yaml
  label: Zesty Tokens API
  slug: zesty-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zesty/openapi/zesty-tokens-api-openapi.yml
- filename: zesty-users-api-openapi.yml
  format: yaml
  label: Zesty Users API
  slug: zesty-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zesty/openapi/zesty-users-api-openapi.yml
- filename: zesty-webhooks-api-openapi.yml
  format: yaml
  label: Zesty Webhooks API
  slug: zesty-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zesty/openapi/zesty-webhooks-api-openapi.yml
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
  domain: zesty.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - postman
  - stripe
hosts:
- cert_expires: Jun  6 15:27:50 2027 GMT
  host: www.zesty.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  8 12:46:37 2027 GMT
  host: docs.zesty.io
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
- cert_expires: Jan 19 23:59:59 2027 GMT
  host: accounts.api.zesty.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zesty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zesty, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zesty
provider_slug: zesty
slug: zesty-domain-security
source_filename: zesty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zesty.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  6 15:27:50 2027 GMT\n  hsts: false\n- host: docs.zesty.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:46:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: accounts.api.zesty.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: zesty.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n \
  \ dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zesty/security/zesty-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- CMS
- Composable
- Content Management
- GraphQL
- Headless CMS
- Media
---
