---
api_specs:
- filename: kadena-block-api-openapi.yml
  format: yaml
  label: Kadena Block API
  slug: kadena-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-block-api-openapi.yml
- filename: kadena-blockhash-api-openapi.yml
  format: yaml
  label: Kadena Blockhash API
  slug: kadena-blockhash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-blockhash-api-openapi.yml
- filename: kadena-config-api-openapi.yml
  format: yaml
  label: Kadena Config API
  slug: kadena-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-config-api-openapi.yml
- filename: kadena-cut-api-openapi.yml
  format: yaml
  label: Kadena Cut API
  slug: kadena-cut-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-cut-api-openapi.yml
- filename: kadena-endpoint-listen-api-openapi.yml
  format: yaml
  label: Kadena Endpoint Listen API
  slug: kadena-endpoint-listen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-endpoint-listen-api-openapi.yml
- filename: kadena-endpoint-local-api-openapi.yml
  format: yaml
  label: Kadena Endpoint Local API
  slug: kadena-endpoint-local-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-endpoint-local-api-openapi.yml
- filename: kadena-endpoint-poll-api-openapi.yml
  format: yaml
  label: Kadena Endpoint Poll API
  slug: kadena-endpoint-poll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-endpoint-poll-api-openapi.yml
- filename: kadena-endpoint-private-api-openapi.yml
  format: yaml
  label: Kadena Endpoint Private API
  slug: kadena-endpoint-private-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-endpoint-private-api-openapi.yml
- filename: kadena-endpoint-send-api-openapi.yml
  format: yaml
  label: Kadena Endpoint Send API
  slug: kadena-endpoint-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-endpoint-send-api-openapi.yml
- filename: kadena-endpoint-spv-api-openapi.yml
  format: yaml
  label: Kadena Endpoint Spv API
  slug: kadena-endpoint-spv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-endpoint-spv-api-openapi.yml
- filename: kadena-header-api-openapi.yml
  format: yaml
  label: Kadena Header API
  slug: kadena-header-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-header-api-openapi.yml
- filename: kadena-mempool-api-openapi.yml
  format: yaml
  label: Kadena Mempool API
  slug: kadena-mempool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-mempool-api-openapi.yml
- filename: kadena-mining-api-openapi.yml
  format: yaml
  label: Kadena Mining API
  slug: kadena-mining-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-mining-api-openapi.yml
- filename: kadena-misc-api-openapi.yml
  format: yaml
  label: Kadena Misc API
  slug: kadena-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-misc-api-openapi.yml
- filename: kadena-payload-api-openapi.yml
  format: yaml
  label: Kadena Payload API
  slug: kadena-payload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-payload-api-openapi.yml
- filename: kadena-peer-api-openapi.yml
  format: yaml
  label: Kadena Peer API
  slug: kadena-peer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadena/openapi/kadena-peer-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kadena.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chainweb.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 04:08:55 2027 GMT
  host: kadena.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 05:27:39 2027 GMT
  host: docs.kadena.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.chainweb.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kadena Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kadena, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kadena
provider_slug: kadena
slug: kadena-domain-security
source_filename: kadena-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kadena.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 04:08:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.kadena.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 05:27:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.chainweb.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: kadena.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: chainweb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n\
  \  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kadena/security/kadena-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Web3
- Blockchain
- Smart Contracts
- Proof of Work
- Layer 1
- Cryptocurrency
- Developer Tools
- Decentralized
---
