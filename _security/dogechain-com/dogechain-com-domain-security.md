---
api_specs:
- filename: dogechain-com-address-api-openapi.yml
  format: yaml
  label: Dogechain Address API
  slug: dogechain-com-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dogechain-com/openapi/dogechain-com-address-api-openapi.yml
- filename: dogechain-com-block-api-openapi.yml
  format: yaml
  label: Dogechain Block API
  slug: dogechain-com-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dogechain-com/openapi/dogechain-com-block-api-openapi.yml
- filename: dogechain-com-blocks-api-openapi.yml
  format: yaml
  label: Dogechain Blocks API
  slug: dogechain-com-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dogechain-com/openapi/dogechain-com-blocks-api-openapi.yml
- filename: dogechain-com-chart-api-openapi.yml
  format: yaml
  label: Dogechain Chart API
  slug: dogechain-com-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dogechain-com/openapi/dogechain-com-chart-api-openapi.yml
- filename: dogechain-com-fees-api-openapi.yml
  format: yaml
  label: Dogechain Fees API
  slug: dogechain-com-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dogechain-com/openapi/dogechain-com-fees-api-openapi.yml
- filename: dogechain-com-find-api-openapi.yml
  format: yaml
  label: Dogechain Find API
  slug: dogechain-com-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dogechain-com/openapi/dogechain-com-find-api-openapi.yml
- filename: dogechain-com-labels-api-openapi.yml
  format: yaml
  label: Dogechain Labels API
  slug: dogechain-com-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dogechain-com/openapi/dogechain-com-labels-api-openapi.yml
- filename: dogechain-com-live-api-openapi.yml
  format: yaml
  label: Dogechain Live API
  slug: dogechain-com-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dogechain-com/openapi/dogechain-com-live-api-openapi.yml
- filename: dogechain-com-network-api-openapi.yml
  format: yaml
  label: Dogechain Network API
  slug: dogechain-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dogechain-com/openapi/dogechain-com-network-api-openapi.yml
- filename: dogechain-com-richlist-api-openapi.yml
  format: yaml
  label: Dogechain Richlist API
  slug: dogechain-com-richlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dogechain-com/openapi/dogechain-com-richlist-api-openapi.yml
- filename: dogechain-com-supply-api-openapi.yml
  format: yaml
  label: Dogechain Supply API
  slug: dogechain-com-supply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dogechain-com/openapi/dogechain-com-supply-api-openapi.yml
- filename: dogechain-com-tx-api-openapi.yml
  format: yaml
  label: Dogechain Tx API
  slug: dogechain-com-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dogechain-com/openapi/dogechain-com-tx-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dogechain.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 22:14:50 2027 GMT
  host: dogechain.com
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
name: Dogechain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dogechain, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Dogechain
provider_slug: dogechain-com
slug: dogechain-com-domain-security
source_filename: dogechain-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dogechain.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 22:14:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dogechain.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dogechain-com/security/dogechain-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Explorer
- Dogecoin
- Cryptocurrency
---
