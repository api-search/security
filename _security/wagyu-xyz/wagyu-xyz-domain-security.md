---
api_specs:
- filename: wagyu-xyz-activity-api-openapi.yml
  format: yaml
  label: Wagyu Swap Activity API
  slug: wagyu-xyz-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-activity-api-openapi.yml
- filename: wagyu-xyz-bridge-api-openapi.yml
  format: yaml
  label: Wagyu Swap Bridge API
  slug: wagyu-xyz-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-bridge-api-openapi.yml
- filename: wagyu-xyz-coinflip-api-openapi.yml
  format: yaml
  label: Wagyu Swap Coinflip API
  slug: wagyu-xyz-coinflip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-coinflip-api-openapi.yml
- filename: wagyu-xyz-config-api-openapi.yml
  format: yaml
  label: Wagyu Swap Config API
  slug: wagyu-xyz-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-config-api-openapi.yml
- filename: wagyu-xyz-orders-api-openapi.yml
  format: yaml
  label: Wagyu Swap Orders API
  slug: wagyu-xyz-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-orders-api-openapi.yml
- filename: wagyu-xyz-points-api-openapi.yml
  format: yaml
  label: Wagyu Swap Points API
  slug: wagyu-xyz-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-points-api-openapi.yml
- filename: wagyu-xyz-stats-api-openapi.yml
  format: yaml
  label: Wagyu Swap Stats API
  slug: wagyu-xyz-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-stats-api-openapi.yml
- filename: wagyu-xyz-swaps-api-openapi.yml
  format: yaml
  label: Wagyu Swap Swaps API
  slug: wagyu-xyz-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-swaps-api-openapi.yml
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
  domain: wagyu.xyz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 15 16:48:20 2027 GMT
  host: wagyu.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 01:49:39 2027 GMT
  host: docs.wagyu.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 16:48:20 2027 GMT
  host: api.wagyu.xyz
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wagyu Swap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wagyu Swap, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wagyu Swap
provider_slug: wagyu-xyz
slug: wagyu-xyz-domain-security
source_filename: wagyu-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wagyu.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 16:48:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.wagyu.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 01:49:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.wagyu.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 16:48:20 2027 GMT\n  hsts: false\ndomains:\n- domain: wagyu.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wagyu-xyz/security/wagyu-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Cryptocurrency
- Decentralized
- Swap
- Privacy
---
