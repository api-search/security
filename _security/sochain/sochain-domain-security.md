---
api_specs:
- filename: sochain-account-api-openapi.yml
  format: yaml
  label: SoChain Account API
  slug: sochain-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-account-api-openapi.yml
- filename: sochain-addresses-api-openapi.yml
  format: yaml
  label: SoChain Addresses API
  slug: sochain-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-addresses-api-openapi.yml
- filename: sochain-blocks-api-openapi.yml
  format: yaml
  label: SoChain Blocks API
  slug: sochain-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-blocks-api-openapi.yml
- filename: sochain-buckets-api-openapi.yml
  format: yaml
  label: SoChain Buckets API
  slug: sochain-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-buckets-api-openapi.yml
- filename: sochain-charts-api-openapi.yml
  format: yaml
  label: SoChain Charts API
  slug: sochain-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-charts-api-openapi.yml
- filename: sochain-network-price-api-openapi.yml
  format: yaml
  label: SoChain Network & price API
  slug: sochain-network-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-network-price-api-openapi.yml
- filename: sochain-sochain-api-api-openapi.yml
  format: yaml
  label: SoChain SoChain API
  slug: sochain-sochain-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-sochain-api-api-openapi.yml
- filename: sochain-transactions-api-openapi.yml
  format: yaml
  label: SoChain Transactions API
  slug: sochain-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-transactions-api-openapi.yml
- filename: sochain-webhooks-api-openapi.yml
  format: yaml
  label: SoChain Webhooks API
  slug: sochain-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:support@block.io"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-24'
    index:
    - alpn:
      - h2
      target: sochain.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: sochain.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Mar  7 20:58:46 2027 GMT
  host: sochain.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SoChain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SoChain, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SoChain
provider_slug: sochain
slug: sochain-domain-security
source_filename: sochain-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sochain.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:58:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sochain.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:support@block.io\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: true\n    index:\n    - target: sochain.com\n    \
  \  alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/sochain/security/sochain-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Blockchain
- Bitcoin
- Cryptocurrency
- Blockchain Explorer
- Litecoin
- Dogecoin
- Zcash
- Webhook
- MCP
---
