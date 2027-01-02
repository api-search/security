---
api_specs:
- filename: mart-dev-linked-in-api-openapi.yml
  format: yaml
  label: Mart.dev Linked In API
  slug: mart-dev-linked-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mart-dev/openapi/mart-dev-linked-in-api-openapi.yml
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
  domain: mart.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: mart.dev
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mart.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mart.dev, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mart.dev
provider_slug: mart-dev
slug: mart-dev-domain-security
source_filename: mart-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mart.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: mart.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mart-dev/security/mart-dev-domain-security.yml
summary_line: DMARC
tags:
- Company
- Data
- LinkedIn
- Unofficial
---
