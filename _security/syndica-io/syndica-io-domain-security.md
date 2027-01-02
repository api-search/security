---
api_specs:
- filename: syndica-io-asyncapi.yml
  format: yaml
  label: Syndica Solana RPC (WebSocket) API
  slug: syndica-solana-rpc-websocket-api
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/syndica-io/refs/heads/main/asyncapi/syndica-io-asyncapi.yml
- filename: syndica-io-asyncapi.yml
  format: yaml
  label: Syndica ChainStream API
  slug: syndica-chainstream-api
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/syndica-io/refs/heads/main/asyncapi/syndica-io-asyncapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: syndica.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: www.syndica.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: syndica.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 23 00:14:21 2027 GMT
  host: docs.syndica.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Syndica Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Syndica, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Syndica
provider_slug: syndica-io
slug: syndica-io-domain-security
source_filename: syndica-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.syndica.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: false\n- host: syndica.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: false\n- host: docs.syndica.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 23 00:14:21 2027 GMT\n  hsts: false\ndomains:\n- domain: syndica.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/syndica-io/security/syndica-io-domain-security.yml
summary_line: TLSv1.2
tags:
- Solana
- Blockchain
- Web3
- RPC
- Streaming
- Infrastructure
- Validator
- Staking
- Real-Time
---
