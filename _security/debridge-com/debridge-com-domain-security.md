---
api_specs:
- filename: debridge-com-appcontrollerv10-api-openapi.yml
  format: yaml
  label: deBridge App Controller V10 API
  slug: debridge-com-appcontrollerv10-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debridge-com/openapi/debridge-com-appcontrollerv10-api-openapi.yml
- filename: debridge-com-dln-api-openapi.yml
  format: yaml
  label: deBridge DLN API
  slug: debridge-com-dln-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debridge-com/openapi/debridge-com-dln-api-openapi.yml
- filename: debridge-com-orders-api-openapi.yml
  format: yaml
  label: deBridge Orders API
  slug: debridge-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debridge-com/openapi/debridge-com-orders-api-openapi.yml
- filename: debridge-com-samechainswap-api-openapi.yml
  format: yaml
  label: deBridge Same Chain Swap API
  slug: debridge-com-samechainswap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debridge-com/openapi/debridge-com-samechainswap-api-openapi.yml
- filename: debridge-com-satistics-api-openapi.yml
  format: yaml
  label: deBridge Satistics API
  slug: debridge-com-satistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debridge-com/openapi/debridge-com-satistics-api-openapi.yml
- filename: debridge-com-single-chain-swap-api-openapi.yml
  format: yaml
  label: deBridge single chain swap API
  slug: debridge-com-single-chain-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debridge-com/openapi/debridge-com-single-chain-swap-api-openapi.yml
- filename: debridge-com-tokenmetadata-api-openapi.yml
  format: yaml
  label: deBridge Token Metadata API
  slug: debridge-com-tokenmetadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debridge-com/openapi/debridge-com-tokenmetadata-api-openapi.yml
- filename: debridge-com-transaction-api-openapi.yml
  format: yaml
  label: deBridge Transaction API
  slug: debridge-com-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debridge-com/openapi/debridge-com-transaction-api-openapi.yml
- filename: debridge-com-users-api-openapi.yml
  format: yaml
  label: deBridge Users API
  slug: debridge-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debridge-com/openapi/debridge-com-users-api-openapi.yml
- filename: debridge-com-utils-api-openapi.yml
  format: yaml
  label: deBridge Utils API
  slug: debridge-com-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debridge-com/openapi/debridge-com-utils-api-openapi.yml
- filename: debridge-com-order-events-api-openapi.yml
  format: yaml
  label: deBridge Order Events API
  slug: debridge-com-order-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debridge-com/openapi/debridge-com-order-events-api-openapi.yml
- filename: debridge-com-referral-program-api-openapi.yml
  format: yaml
  label: deBridge Referral Program API
  slug: debridge-com-referral-program-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debridge-com/openapi/debridge-com-referral-program-api-openapi.yml
- filename: debridge-com-terms-and-conditions-api-openapi.yml
  format: yaml
  label: deBridge Terms And Conditions API
  slug: debridge-com-terms-and-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debridge-com/openapi/debridge-com-terms-and-conditions-api-openapi.yml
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
  domain: debridge.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: debridge.finance
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 18 11:06:59 2027 GMT
  host: debridge.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 08:41:03 2027 GMT
  host: docs.debridge.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 27 17:14:30 2027 GMT
  host: dln.debridge.finance
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: deBridge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for deBridge, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: deBridge
provider_slug: debridge-com
slug: debridge-com-domain-security
source_filename: debridge-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: debridge.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 11:06:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.debridge.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 08:41:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dln.debridge.finance\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 17:14:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: debridge.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: debridge.finance\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/debridge-com/security/debridge-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cross-Chain Bridge
- DeFi Infrastructure
- Crypto Swaps
- Analytics
---
