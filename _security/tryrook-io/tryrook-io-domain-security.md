---
api_specs:
- filename: tryrook-io-client-uuid-api-openapi.yml
  format: yaml
  label: ROOK Client Uuid API
  slug: tryrook-io-client-uuid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrook-io/openapi/tryrook-io-client-uuid-api-openapi.yml
- filename: tryrook-io-extraction-app-api-openapi.yml
  format: yaml
  label: ROOK Extraction App API
  slug: tryrook-io-extraction-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrook-io/openapi/tryrook-io-extraction-app-api-openapi.yml
- filename: tryrook-io-user-id-api-openapi.yml
  format: yaml
  label: ROOK User Id API
  slug: tryrook-io-user-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrook-io/openapi/tryrook-io-user-id-api-openapi.yml
- filename: tryrook-io-user-profile-api-openapi.yml
  format: yaml
  label: ROOK User Profile API
  slug: tryrook-io-user-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrook-io/openapi/tryrook-io-user-profile-api-openapi.yml
- filename: tryrook-io-webhooks-api-openapi.yml
  format: yaml
  label: ROOK Webhooks API
  slug: tryrook-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrook-io/openapi/tryrook-io-webhooks-api-openapi.yml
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
  dnssec_validated: false
  domain: tryrook.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rook-connect.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 21 20:15:19 2027 GMT
  host: www.tryrook.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 20 00:58:10 2027 GMT
  host: docs.tryrook.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 28 18:34:04 2027 GMT
  host: api.rook-connect.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ROOK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ROOK, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ROOK
provider_slug: tryrook-io
slug: tryrook-io-domain-security
source_filename: tryrook-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tryrook.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 20:15:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.tryrook.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 00:58:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.rook-connect.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 18:34:04 2027 GMT\n  hsts: null\ndomains:\n- domain: tryrook.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n \
  \ mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: rook-connect.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tryrook-io/security/tryrook-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Health
- Data Integration
- Wearables
- Healthcare
---
