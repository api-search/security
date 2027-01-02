---
api_specs:
- filename: glassnode-addresses-api-openapi.yml
  format: yaml
  label: Glassnode Addresses API
  slug: glassnode-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glassnode/openapi/glassnode-addresses-api-openapi.yml
- filename: glassnode-derivatives-api-openapi.yml
  format: yaml
  label: Glassnode Derivatives API
  slug: glassnode-derivatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glassnode/openapi/glassnode-derivatives-api-openapi.yml
- filename: glassnode-distribution-api-openapi.yml
  format: yaml
  label: Glassnode Distribution API
  slug: glassnode-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glassnode/openapi/glassnode-distribution-api-openapi.yml
- filename: glassnode-indicators-api-openapi.yml
  format: yaml
  label: Glassnode Indicators API
  slug: glassnode-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glassnode/openapi/glassnode-indicators-api-openapi.yml
- filename: glassnode-macro-api-openapi.yml
  format: yaml
  label: Glassnode Macro API
  slug: glassnode-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glassnode/openapi/glassnode-macro-api-openapi.yml
- filename: glassnode-market-api-openapi.yml
  format: yaml
  label: Glassnode Market API
  slug: glassnode-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glassnode/openapi/glassnode-market-api-openapi.yml
- filename: glassnode-metadata-api-openapi.yml
  format: yaml
  label: Glassnode Metadata API
  slug: glassnode-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glassnode/openapi/glassnode-metadata-api-openapi.yml
- filename: glassnode-options-api-openapi.yml
  format: yaml
  label: Glassnode Options API
  slug: glassnode-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glassnode/openapi/glassnode-options-api-openapi.yml
- filename: glassnode-supply-api-openapi.yml
  format: yaml
  label: Glassnode Supply API
  slug: glassnode-supply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glassnode/openapi/glassnode-supply-api-openapi.yml
- filename: glassnode-transactions-api-openapi.yml
  format: yaml
  label: Glassnode Transactions API
  slug: glassnode-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glassnode/openapi/glassnode-transactions-api-openapi.yml
- filename: glassnode-treasuries-api-openapi.yml
  format: yaml
  label: Glassnode Treasuries API
  slug: glassnode-treasuries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glassnode/openapi/glassnode-treasuries-api-openapi.yml
- filename: glassnode-user-api-openapi.yml
  format: yaml
  label: Glassnode User API
  slug: glassnode-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glassnode/openapi/glassnode-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: glassnode.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb 13 21:07:20 2027 GMT
  host: glassnode.com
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
- cert_expires: Feb 25 14:01:56 2027 GMT
  host: docs.glassnode.com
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
- cert_expires: Feb 13 21:07:20 2027 GMT
  host: api.glassnode.com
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
name: Glassnode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Glassnode, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Glassnode
provider_slug: glassnode
slug: glassnode-domain-security
source_filename: glassnode-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: glassnode.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:07:20 2027 GMT\n  hsts: null\n- host: docs.glassnode.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:01:56 2027 GMT\n  hsts: null\n- host: api.glassnode.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:07:20 2027 GMT\n  hsts: null\ndomains:\n- domain: glassnode.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/glassnode/security/glassnode-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Web3
- Cryptocurrency
- Onchain
- Analytics
- Metrics
- Bitcoin
- Ethereum
- Institutional
---
