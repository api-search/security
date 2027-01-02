---
api_specs:
- filename: quicknode-asyncapi.yml
  format: yaml
  label: QuickNode Core RPC API
  slug: core-rpc
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/quicknode/asyncapi/quicknode-asyncapi.yml
- filename: quicknode-account-api-openapi.yml
  format: yaml
  label: QuickNode Account API
  slug: quicknode-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quicknode/openapi/quicknode-account-api-openapi.yml
- filename: quicknode-batch-api-openapi.yml
  format: yaml
  label: QuickNode Batch API
  slug: quicknode-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quicknode/openapi/quicknode-batch-api-openapi.yml
- filename: quicknode-database-api-openapi.yml
  format: yaml
  label: QuickNode Database API
  slug: quicknode-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quicknode/openapi/quicknode-database-api-openapi.yml
- filename: quicknode-gateway-api-openapi.yml
  format: yaml
  label: QuickNode Gateway API
  slug: quicknode-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quicknode/openapi/quicknode-gateway-api-openapi.yml
- filename: quicknode-keys-api-openapi.yml
  format: yaml
  label: QuickNode Keys API
  slug: quicknode-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quicknode/openapi/quicknode-keys-api-openapi.yml
- filename: quicknode-logs-api-openapi.yml
  format: yaml
  label: QuickNode Logs API
  slug: quicknode-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quicknode/openapi/quicknode-logs-api-openapi.yml
- filename: quicknode-pinning-api-openapi.yml
  format: yaml
  label: QuickNode Pinning API
  slug: quicknode-pinning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quicknode/openapi/quicknode-pinning-api-openapi.yml
- filename: quicknode-streams-api-openapi.yml
  format: yaml
  label: QuickNode Streams API
  slug: quicknode-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quicknode/openapi/quicknode-streams-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quicknode.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - stripe
hosts:
- cert_expires: Feb 20 18:18:08 2027 GMT
  host: www.quicknode.com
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
- cert_expires: Feb 20 18:18:08 2027 GMT
  host: api.quicknode.com
  hsts: null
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
- cert_expires: Feb 20 18:18:08 2027 GMT
  host: marketplace.quicknode.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: QuickNode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QuickNode, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: QuickNode
provider_slug: quicknode
slug: quicknode-domain-security
source_filename: quicknode-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.quicknode.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:18:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.quicknode.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:18:08 2027 GMT\n  hsts: null\n- host: marketplace.quicknode.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:18:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quicknode.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - apple\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quicknode/security/quicknode-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web3
- Blockchain
- RPC
- Streams
- IPFS
- Multi-Chain
- Real-Time
- A2A
- Ethereum
---
