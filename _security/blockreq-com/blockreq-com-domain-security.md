---
api_specs:
- filename: blockreq-com-build-openapi-generated.yml
  format: yaml
  label: BlockReq build API
  slug: build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockreq-com/openapi/_ae-authored/blockreq-com-build-openapi-generated.yml
- filename: blockreq-com-getting-started-openapi-generated.yml
  format: yaml
  label: BlockReq Getting Started API
  slug: getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockreq-com/openapi/_ae-authored/blockreq-com-getting-started-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: blockreq.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: blockreq.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Feb  9 15:14:53 2027 GMT
  host: blockreq.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 26 16:29:01 2027 GMT
  host: arc-rpc.blockreq.com
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BlockReq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BlockReq, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: BlockReq
provider_slug: blockreq-com
slug: blockreq-com-domain-security
source_filename: blockreq-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blockreq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:14:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: arc-rpc.blockreq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 16:29:01 2027 GMT\n  hsts: false\ndomains:\n- domain: blockreq.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target:\
  \ blockreq.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/blockreq-com/security/blockreq-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Blockchain
- RPC
- EVM
- Infrastructure
- Developer Tools
---
