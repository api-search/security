---
api_specs:
- filename: connext-batched-intents-api-openapi.yml
  format: yaml
  label: Everclear Batched Intents API
  slug: connext-batched-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connext/openapi/connext-batched-intents-api-openapi.yml
- filename: connext-configs-api-openapi.yml
  format: yaml
  label: Everclear Configs API
  slug: connext-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connext/openapi/connext-configs-api-openapi.yml
- filename: connext-history-api-openapi.yml
  format: yaml
  label: Everclear History API
  slug: connext-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connext/openapi/connext-history-api-openapi.yml
- filename: connext-intents-api-openapi.yml
  format: yaml
  label: Everclear Intents API
  slug: connext-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connext/openapi/connext-intents-api-openapi.yml
- filename: connext-invoices-api-openapi.yml
  format: yaml
  label: Everclear Invoices API
  slug: connext-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connext/openapi/connext-invoices-api-openapi.yml
- filename: connext-routes-api-openapi.yml
  format: yaml
  label: Everclear Routes API
  slug: connext-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connext/openapi/connext-routes-api-openapi.yml
- filename: connext-solana-api-openapi.yml
  format: yaml
  label: Everclear Solana API
  slug: connext-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connext/openapi/connext-solana-api-openapi.yml
- filename: connext-tron-api-openapi.yml
  format: yaml
  label: Everclear Tron API
  slug: connext-tron-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connext/openapi/connext-tron-api-openapi.yml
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
  dnssec_validated: false
  domain: connext.network
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: everclear.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 16:12:26 2027 GMT
  host: www.connext.network
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 03:14:21 2027 GMT
  host: docs.everclear.org
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  5 19:36:40 2027 GMT
  host: api.everclear.org
  hsts: null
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
name: Everclear Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Everclear, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Everclear
provider_slug: connext
slug: connext-domain-security
source_filename: connext-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.connext.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 16:12:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.everclear.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 03:14:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.everclear.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 19:36:40 2027 GMT\n  hsts: null\ndomains:\n- domain: connext.network\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: everclear.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/connext/security/connext-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Blockchain
- Cryptocurrency
- Web3
- Interoperability
- Cross-Chain
- Bridging
- Settlement
- Liquidity
- Intents
- DeFi
- Chain Abstraction
- Defunct
---
