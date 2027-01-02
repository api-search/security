---
api_specs:
- filename: blockstack-org-api-openapi-generated.yml
  format: yaml
  label: Stacks api API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockstack-org/openapi/_ae-authored/blockstack-org-api-openapi-generated.yml
- filename: blockstack-org-core-openapi-generated.yml
  format: yaml
  label: Stacks core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockstack-org/openapi/_ae-authored/blockstack-org-core-openapi-generated.yml
- filename: blockstack-org-stacks.js-openapi-generated.yml
  format: yaml
  label: Stacks stacks.js API
  slug: stacks.js-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockstack-org/openapi/_ae-authored/blockstack-org-stacks.js-openapi-generated.yml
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
  domain: blockstack.org
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: stacks.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 18:29:28 2027 GMT
  host: www.blockstack.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 02:58:57 2027 GMT
  host: docs.stacks.co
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
- cert_expires: Feb 20 12:17:07 2027 GMT
  host: api.hiro.so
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Stacks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stacks, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stacks
provider_slug: blockstack-org
slug: blockstack-org-domain-security
source_filename: blockstack-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.blockstack.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 18:29:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.stacks.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 02:58:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.hiro.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 12:17:07 2027 GMT\n  hsts: false\ndomains:\n- domain: blockstack.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - globalsign\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: stacks.co\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blockstack-org/security/blockstack-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Bitcoin Staking
- Self-Custodial
- DeFi
- Smart Contracts
- Layer 2
- Institutional Crypto
---
