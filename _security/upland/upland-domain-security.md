---
api_specs:
- filename: upland-accounts-api-openapi.yml
  format: yaml
  label: Upland Accounts API
  slug: upland-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-accounts-api-openapi.yml
- filename: upland-application-usage-api-openapi.yml
  format: yaml
  label: Upland Application Usage API
  slug: upland-application-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-application-usage-api-openapi.yml
- filename: upland-authentication-api-openapi.yml
  format: yaml
  label: Upland Authentication API
  slug: upland-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-authentication-api-openapi.yml
- filename: upland-chain-api-openapi.yml
  format: yaml
  label: Upland Chain API
  slug: upland-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-chain-api-openapi.yml
- filename: upland-dev-shops-api-openapi.yml
  format: yaml
  label: Upland Dev Shops API
  slug: upland-dev-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-dev-shops-api-openapi.yml
- filename: upland-escrow-containers-api-openapi.yml
  format: yaml
  label: Upland Escrow Containers API
  slug: upland-escrow-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-escrow-containers-api-openapi.yml
- filename: upland-generic-api-openapi.yml
  format: yaml
  label: Upland Generic API
  slug: upland-generic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-generic-api-openapi.yml
- filename: upland-history-api-openapi.yml
  format: yaml
  label: Upland History API
  slug: upland-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-history-api-openapi.yml
- filename: upland-hyperion-history-api-for-upland-chain-api-openapi.yml
  format: yaml
  label: Upland Hyperion History API For UPLAND Chain API
  slug: upland-hyperion-history-api-for-upland-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-hyperion-history-api-for-upland-chain-api-openapi.yml
- filename: upland-internal-api-openapi.yml
  format: yaml
  label: Upland Internal API
  slug: upland-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-internal-api-openapi.yml
- filename: upland-node-api-openapi.yml
  format: yaml
  label: Upland Node API
  slug: upland-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-node-api-openapi.yml
- filename: upland-state-api-openapi.yml
  format: yaml
  label: Upland State API
  slug: upland-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-state-api-openapi.yml
- filename: upland-stats-api-openapi.yml
  format: yaml
  label: Upland Stats API
  slug: upland-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-stats-api-openapi.yml
- filename: upland-status-api-openapi.yml
  format: yaml
  label: Upland Status API
  slug: upland-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-status-api-openapi.yml
- filename: upland-system-api-openapi.yml
  format: yaml
  label: Upland System API
  slug: upland-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-system-api-openapi.yml
- filename: upland-tournaments-api-openapi.yml
  format: yaml
  label: Upland Tournaments API
  slug: upland-tournaments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-tournaments-api-openapi.yml
- filename: upland-upland-user-api-openapi.yml
  format: yaml
  label: Upland Upland User API
  slug: upland-upland-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upland/openapi/upland-upland-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: upland.me
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Mar 14 15:05:42 2027 GMT
  host: upland.me
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 12:41:00 2027 GMT
  host: docs.developers.upland.me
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
- cert_expires: Feb 28 16:50:38 2027 GMT
  host: api.prod.upland.me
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
name: Upland Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Upland, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Upland
provider_slug: upland
slug: upland-domain-security
source_filename: upland-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upland.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 15:05:42 2027 GMT\n  hsts: false\n- host: docs.developers.upland.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 12:41:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.prod.upland.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 16:50:38 2027 GMT\n  hsts: null\ndomains:\n- domain: upland.me\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upland/security/upland-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Metaverse
- Web3
- Gaming
- Blockchain
- NFT
- Virtual Real Estate
- Digital Assets
- Escrow
- Tournaments
- Antelope
- Webhook
- Developer Platform
---
