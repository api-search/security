---
api_specs:
- filename: gameflip-account-api-openapi.yml
  format: yaml
  label: Gameflip Account API
  slug: gameflip-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameflip/openapi/gameflip-account-api-openapi.yml
- filename: gameflip-exchange-api-openapi.yml
  format: yaml
  label: Gameflip Exchange API
  slug: gameflip-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameflip/openapi/gameflip-exchange-api-openapi.yml
- filename: gameflip-listing-api-openapi.yml
  format: yaml
  label: Gameflip Listing API
  slug: gameflip-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameflip/openapi/gameflip-listing-api-openapi.yml
- filename: gameflip-profile-api-openapi.yml
  format: yaml
  label: Gameflip Profile API
  slug: gameflip-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameflip/openapi/gameflip-profile-api-openapi.yml
- filename: gameflip-steam-bulk-api-openapi.yml
  format: yaml
  label: Gameflip Steam Bulk API
  slug: gameflip-steam-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameflip/openapi/gameflip-steam-bulk-api-openapi.yml
- filename: gameflip-steam-escrow-api-openapi.yml
  format: yaml
  label: Gameflip Steam Escrow API
  slug: gameflip-steam-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameflip/openapi/gameflip-steam-escrow-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gameflip.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa:
  - 0 issuewild "amazonaws.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fingershock.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: gameflip.com
  hsts: true
  hsts_max_age: 31556926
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
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: production-gameflip.fingershock.com
  hsts: null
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
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: test-gameflip.fingershock.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gameflip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gameflip, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Gameflip
provider_slug: gameflip
slug: gameflip-domain-security
source_filename: gameflip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gameflip.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: production-gameflip.fingershock.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\n- host: test-gameflip.fingershock.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: gameflip.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazonaws.com\"\
  \n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fingershock.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gameflip/security/gameflip-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Gaming
- Marketplace
- Digital Goods
- E-Commerce
- Payments
- Wallets
- Listings
- Steam
- Gift Cards
---
