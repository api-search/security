---
api_specs:
- filename: radicle-issues-api-openapi.yml
  format: yaml
  label: Radicle Issues API
  slug: radicle-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radicle/openapi/radicle-issues-api-openapi.yml
- filename: radicle-node-api-openapi.yml
  format: yaml
  label: Radicle Node API
  slug: radicle-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radicle/openapi/radicle-node-api-openapi.yml
- filename: radicle-patches-api-openapi.yml
  format: yaml
  label: Radicle Patches API
  slug: radicle-patches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radicle/openapi/radicle-patches-api-openapi.yml
- filename: radicle-repositories-api-openapi.yml
  format: yaml
  label: Radicle Repositories API
  slug: radicle-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radicle/openapi/radicle-repositories-api-openapi.yml
- filename: radicle-service-api-openapi.yml
  format: yaml
  label: Radicle Service API
  slug: radicle-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radicle/openapi/radicle-service-api-openapi.yml
- filename: radicle-source-api-openapi.yml
  format: yaml
  label: Radicle Source API
  slug: radicle-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radicle/openapi/radicle-source-api-openapi.yml
- filename: radicle-stats-api-openapi.yml
  format: yaml
  label: Radicle Stats API
  slug: radicle-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radicle/openapi/radicle-stats-api-openapi.yml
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
  domain: radicle.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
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
  domain: radicle.network
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 18:31:04 2027 GMT
  host: radicle.dev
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
- cert_expires: Feb 12 21:43:46 2027 GMT
  host: radicle.network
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
- cert_expires: Mar  6 23:19:41 2027 GMT
  host: seed.radicle.xyz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Radicle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Radicle, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Radicle
provider_slug: radicle
slug: radicle-domain-security
source_filename: radicle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: radicle.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 18:31:04 2027 GMT\n  hsts: false\n- host: radicle.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:43:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: seed.radicle.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:19:41 2027 GMT\n  hsts: false\ndomains:\n- domain: radicle.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: radicle.network\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/radicle/security/radicle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Developer Tools
- Code Collaboration
- Version Control
- Peer-to-Peer
- Open Source
- Decentralized
- Developer Tools API
---
