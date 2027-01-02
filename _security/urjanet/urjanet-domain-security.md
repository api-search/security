---
api_specs:
- filename: urjanet-authentication-api-openapi.yml
  format: yaml
  label: Urjanet Authentication API
  slug: urjanet-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urjanet/openapi/urjanet-authentication-api-openapi.yml
- filename: urjanet-credentials-connections-api-openapi.yml
  format: yaml
  label: Urjanet Credentials & Connections API
  slug: urjanet-credentials-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urjanet/openapi/urjanet-credentials-connections-api-openapi.yml
- filename: urjanet-meters-api-openapi.yml
  format: yaml
  label: Urjanet Meters API
  slug: urjanet-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urjanet/openapi/urjanet-meters-api-openapi.yml
- filename: urjanet-statements-bills-api-openapi.yml
  format: yaml
  label: Urjanet Statements & Bills API
  slug: urjanet-statements-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urjanet/openapi/urjanet-statements-bills-api-openapi.yml
- filename: urjanet-users-api-openapi.yml
  format: yaml
  label: Urjanet Users API
  slug: urjanet-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urjanet/openapi/urjanet-users-api-openapi.yml
- filename: urjanet-webhooks-api-openapi.yml
  format: yaml
  label: Urjanet Webhooks API
  slug: urjanet-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urjanet/openapi/urjanet-webhooks-api-openapi.yml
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
  domain: urjanet.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: arcadia.com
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
  - docusign
  - dropbox
  - facebook
  - google
  - microsoft
  - slack
  - stripe
  - zendesk
hosts:
- cert_expires: Jun  3 16:02:22 2027 GMT
  host: urjanet.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 19:05:47 2027 GMT
  host: docs.arcadia.com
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
- cert_expires: Jul  3 00:11:11 2027 GMT
  host: api.urjanet.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Urjanet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Urjanet, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Urjanet
provider_slug: urjanet
slug: urjanet-domain-security
source_filename: urjanet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: urjanet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 16:02:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.arcadia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 19:05:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.urjanet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 00:11:11 2027 GMT\n  hsts: null\ndomains:\n- domain: urjanet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: arcadia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - slack\n  - stripe\n  - zendesk\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/urjanet/security/urjanet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Utility Data
- Energy
- Utility Bills
- Aggregation
- Meters
- Sustainability
- Utilities
---
