---
api_specs:
- filename: futureverse-campaigns-api-openapi.yml
  format: yaml
  label: Futureverse Campaigns API
  slug: futureverse-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/futureverse/openapi/futureverse-campaigns-api-openapi.yml
- filename: futureverse-quests-api-openapi.yml
  format: yaml
  label: Futureverse Quests API
  slug: futureverse-quests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/futureverse/openapi/futureverse-quests-api-openapi.yml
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
  domain: futureverse.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - notion
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: therootnetwork.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.futureverse.com
  https: false
  https_record:
    present: false
- cert_expires: Feb 23 08:56:59 2027 GMT
  host: docs.therootnetwork.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: ar-api.futureverse.app
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Futureverse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Futureverse, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Futureverse
provider_slug: futureverse
slug: futureverse-domain-security
source_filename: futureverse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.futureverse.com\n  https_record:\n    present: false\n  https: false\n- host: docs.therootnetwork.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 08:56:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: ar-api.futureverse.app\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: futureverse.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: therootnetwork.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/futureverse/security/futureverse-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Blockchain
- Web3
- Metaverse
- Digital Assets
- NFT
- GraphQL
- Identity
- OpenID Connect
- Asset Registry
- Layer 1
- EVM
- Gaming
- Agent-Native
- MCP
- A2A
---
