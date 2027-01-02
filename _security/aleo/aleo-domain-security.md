---
api_specs:
- filename: aleo-blocks-api-openapi.yml
  format: yaml
  label: Aleo Blocks API
  slug: aleo-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleo/openapi/aleo-blocks-api-openapi.yml
- filename: aleo-chain-api-openapi.yml
  format: yaml
  label: Aleo Chain API
  slug: aleo-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleo/openapi/aleo-chain-api-openapi.yml
- filename: aleo-network-api-openapi.yml
  format: yaml
  label: Aleo Network API
  slug: aleo-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleo/openapi/aleo-network-api-openapi.yml
- filename: aleo-programs-api-openapi.yml
  format: yaml
  label: Aleo Programs API
  slug: aleo-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleo/openapi/aleo-programs-api-openapi.yml
- filename: aleo-transactions-api-openapi.yml
  format: yaml
  label: Aleo Transactions API
  slug: aleo-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleo/openapi/aleo-transactions-api-openapi.yml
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
  domain: aleo.org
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
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: provable.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Mar 10 21:53:48 2027 GMT
  host: aleo.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 00:47:20 2027 GMT
  host: docs.aleo.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 15:15:21 2027 GMT
  host: api.explorer.provable.com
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
name: Aleo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aleo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Aleo
provider_slug: aleo
slug: aleo-domain-security
source_filename: aleo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aleo.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 21:53:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.aleo.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 00:47:20 2027 GMT\n  hsts: false\n- host: api.explorer.provable.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 15:15:21 2027 GMT\n  hsts: null\ndomains:\n- domain: aleo.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: provable.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aleo/security/aleo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Blockchain
- Zero Knowledge
- Cryptography
- Privacy
- Web3
- Developer Tools
- Cryptocurrency
- Smart Contracts
---
