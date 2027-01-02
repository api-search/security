---
api_specs:
- filename: streem-com-companies-api-openapi.yml
  format: yaml
  label: Greply Companies API
  slug: streem-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streem-com/openapi/streem-com-companies-api-openapi.yml
- filename: streem-com-groups-api-openapi.yml
  format: yaml
  label: Greply Groups API
  slug: streem-com-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streem-com/openapi/streem-com-groups-api-openapi.yml
- filename: streem-com-images-api-openapi.yml
  format: yaml
  label: Greply Images API
  slug: streem-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streem-com/openapi/streem-com-images-api-openapi.yml
- filename: streem-com-rooms-api-openapi.yml
  format: yaml
  label: Greply Rooms API
  slug: streem-com-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streem-com/openapi/streem-com-rooms-api-openapi.yml
- filename: streem-com-users-api-openapi.yml
  format: yaml
  label: Greply Users API
  slug: streem-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streem-com/openapi/streem-com-users-api-openapi.yml
- filename: streem-com-webhooks-api-openapi.yml
  format: yaml
  label: Greply Webhooks API
  slug: streem-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streem-com/openapi/streem-com-webhooks-api-openapi.yml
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
  domain: streem.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - microsoft
  - postman
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: streem.cloud
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 23:18:30 2027 GMT
  host: streem.com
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
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: api.prod-us.streem.cloud
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Greply Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Greply, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Greply
provider_slug: streem-com
slug: streem-com-domain-security
source_filename: streem-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: streem.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:18:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.prod-us.streem.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: streem.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: streem.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa:\
  \ []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/streem-com/security/streem-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Analytics
- Real-Time
- API Platform
- Streaming
---
