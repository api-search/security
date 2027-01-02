---
api_specs:
- filename: bettermenu-conversions-api-openapi.yml
  format: yaml
  label: BetterMenu Conversions API
  slug: bettermenu-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bettermenu/openapi/bettermenu-conversions-api-openapi.yml
- filename: bettermenu-entitlements-api-openapi.yml
  format: yaml
  label: BetterMenu Entitlements API
  slug: bettermenu-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bettermenu/openapi/bettermenu-entitlements-api-openapi.yml
- filename: bettermenu-org-api-openapi.yml
  format: yaml
  label: BetterMenu Org API
  slug: bettermenu-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bettermenu/openapi/bettermenu-org-api-openapi.yml
- filename: bettermenu-studio-api-openapi.yml
  format: yaml
  label: BetterMenu Studio API
  slug: bettermenu-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bettermenu/openapi/bettermenu-studio-api-openapi.yml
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
  domain: bettermenu.live
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 04:53:21 2027 GMT
  host: bettermenu.live
  hsts: true
  hsts_max_age: 31556926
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
- cert_expires: Mar 13 04:53:21 2027 GMT
  host: docs.bettermenu.live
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
- cert_expires: Mar 13 04:53:21 2027 GMT
  host: api.bettermenu.live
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
name: BetterMenu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BetterMenu, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BetterMenu
provider_slug: bettermenu
slug: bettermenu-domain-security
source_filename: bettermenu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bettermenu.live\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 04:53:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: docs.bettermenu.live\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 04:53:21 2027 GMT\n  hsts: false\n- host: api.bettermenu.live\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 04:53:21 2027 GMT\n  hsts: null\ndomains:\n- domain: bettermenu.live\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bettermenu/security/bettermenu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Food Tech
- Recipe Formulation
- FDA Compliance
- Software-as-a-Service
- Cloud
---
