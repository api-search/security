---
api_specs:
- filename: alchemy-asyncapi.yml
  format: yaml
  label: Alchemy Node API (JSON-RPC)
  slug: node-rpc
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/alchemy/asyncapi/alchemy-asyncapi.yml
- filename: alchemy-transfers-api-openapi.yml
  format: yaml
  label: Alchemy Transfers API
  slug: transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-transfers-api-openapi.yml
- filename: alchemy-paymaster-api-openapi.yml
  format: yaml
  label: Alchemy Paymaster API
  slug: alchemy-paymaster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-paymaster-api-openapi.yml
- filename: alchemy-policies-api-openapi.yml
  format: yaml
  label: Alchemy Policies API
  slug: alchemy-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-policies-api-openapi.yml
- filename: alchemy-token-balances-api-openapi.yml
  format: yaml
  label: Alchemy Token Balances API
  slug: alchemy-token-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-token-balances-api-openapi.yml
- filename: alchemy-token-metadata-api-openapi.yml
  format: yaml
  label: Alchemy Token Metadata API
  slug: alchemy-token-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-token-metadata-api-openapi.yml
- filename: alchemy-content-api-openapi.yml
  format: yaml
  label: Alchemy Content API
  slug: alchemy-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-content-api-openapi.yml
- filename: alchemy-faucets-api-openapi.yml
  format: yaml
  label: Alchemy Faucets API
  slug: alchemy-faucets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-faucets-api-openapi.yml
- filename: alchemy-site-api-openapi.yml
  format: yaml
  label: Alchemy Site API
  slug: alchemy-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-site-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:certmaster@alchemy.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alchemy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
  - postman
  - slack
  - stripe
hosts:
- cert_expires: Jan 24 16:15:33 2027 GMT
  host: www.alchemy.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 16:15:33 2027 GMT
  host: dashboard.alchemy.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 15:21:15 2027 GMT
  host: manage.g.alchemy.com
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
name: Alchemy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alchemy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Alchemy
provider_slug: alchemy
slug: alchemy-domain-security
source_filename: alchemy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.alchemy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 16:15:33 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: dashboard.alchemy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 16:15:33 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: manage.g.alchemy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 15:21:15 2027 GMT\n  hsts: null\ndomains:\n- domain: alchemy.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:certmaster@alchemy.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - postman\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alchemy/security/alchemy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web3
- Blockchain
- RPC
- NFT
- Indexing
- Account Abstraction
- Real-Time
- Ethereum
---
