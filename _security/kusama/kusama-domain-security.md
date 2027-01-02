---
api_specs:
- filename: kusama-jsonrpc-asyncapi.yml
  format: yaml
  label: Kusama JSON-RPC API
  slug: json-rpc
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/kusama/asyncapi/kusama-jsonrpc-asyncapi.yml
- filename: kusama-accounts-api-openapi.yml
  format: yaml
  label: Kusama Accounts API
  slug: kusama-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-accounts-api-openapi.yml
- filename: kusama-ahm-api-openapi.yml
  format: yaml
  label: Kusama Ahm API
  slug: kusama-ahm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-ahm-api-openapi.yml
- filename: kusama-blocks-api-openapi.yml
  format: yaml
  label: Kusama Blocks API
  slug: kusama-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-blocks-api-openapi.yml
- filename: kusama-contracts-api-openapi.yml
  format: yaml
  label: Kusama Contracts API
  slug: kusama-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-contracts-api-openapi.yml
- filename: kusama-coretime-api-openapi.yml
  format: yaml
  label: Kusama Coretime API
  slug: kusama-coretime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-coretime-api-openapi.yml
- filename: kusama-node-api-openapi.yml
  format: yaml
  label: Kusama Node API
  slug: kusama-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-node-api-openapi.yml
- filename: kusama-pallets-api-openapi.yml
  format: yaml
  label: Kusama Pallets API
  slug: kusama-pallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-pallets-api-openapi.yml
- filename: kusama-paras-api-openapi.yml
  format: yaml
  label: Kusama Paras API
  slug: kusama-paras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-paras-api-openapi.yml
- filename: kusama-rc-accounts-api-openapi.yml
  format: yaml
  label: Kusama rc accounts API
  slug: kusama-rc-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-rc-accounts-api-openapi.yml
- filename: kusama-rc-api-openapi.yml
  format: yaml
  label: Kusama Rc API
  slug: kusama-rc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-rc-api-openapi.yml
- filename: kusama-rc-blocks-api-openapi.yml
  format: yaml
  label: Kusama rc blocks API
  slug: kusama-rc-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-rc-blocks-api-openapi.yml
- filename: kusama-rc-node-api-openapi.yml
  format: yaml
  label: Kusama rc node API
  slug: kusama-rc-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-rc-node-api-openapi.yml
- filename: kusama-rc-pallets-api-openapi.yml
  format: yaml
  label: Kusama rc pallets API
  slug: kusama-rc-pallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-rc-pallets-api-openapi.yml
- filename: kusama-rc-runtime-api-openapi.yml
  format: yaml
  label: Kusama rc runtime API
  slug: kusama-rc-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-rc-runtime-api-openapi.yml
- filename: kusama-rc-staking-api-openapi.yml
  format: yaml
  label: Kusama rc staking API
  slug: kusama-rc-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-rc-staking-api-openapi.yml
- filename: kusama-rc-transaction-api-openapi.yml
  format: yaml
  label: Kusama rc transaction API
  slug: kusama-rc-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-rc-transaction-api-openapi.yml
- filename: kusama-runtime-api-openapi.yml
  format: yaml
  label: Kusama Runtime API
  slug: kusama-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-runtime-api-openapi.yml
- filename: kusama-staking-api-openapi.yml
  format: yaml
  label: Kusama Staking API
  slug: kusama-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-staking-api-openapi.yml
- filename: kusama-trace-api-openapi.yml
  format: yaml
  label: Kusama Trace API
  slug: kusama-trace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-trace-api-openapi.yml
- filename: kusama-transaction-api-openapi.yml
  format: yaml
  label: Kusama Transaction API
  slug: kusama-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kusama/openapi/kusama-transaction-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kusama.network
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: polkadot.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 09:33:48 2027 GMT
  host: kusama.network
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 04:32:42 2027 GMT
  host: kusama-rpc.polkadot.io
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
- host: polkadot-public-sidecar.parity-chains.parity.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kusama Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kusama, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Kusama
provider_slug: kusama
slug: kusama-domain-security
source_filename: kusama-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kusama.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 09:33:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: kusama-rpc.polkadot.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 04:32:42 2027 GMT\n  hsts: null\n- host: polkadot-public-sidecar.parity-chains.parity.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: kusama.network\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: polkadot.io\n\
  \  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kusama/security/kusama-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Blockchain
- Web3
- Polkadot
- Substrate
- JSON-RPC
- Blockchain Data
- Staking
- Governance
- Real-Time
---
