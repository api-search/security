---
api_specs:
- filename: sideshift-ai-account-api-openapi.yml
  format: yaml
  label: SideShift API Account API
  slug: sideshift-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-account-api-openapi.yml
- filename: sideshift-ai-coins-api-openapi.yml
  format: yaml
  label: SideShift API Coins API
  slug: sideshift-ai-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-coins-api-openapi.yml
- filename: sideshift-ai-create-account-api-openapi.yml
  format: yaml
  label: SideShift API Create Account API
  slug: sideshift-ai-create-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-create-account-api-openapi.yml
- filename: sideshift-ai-orders-api-openapi.yml
  format: yaml
  label: SideShift API Orders API
  slug: sideshift-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-orders-api-openapi.yml
- filename: sideshift-ai-pair-api-openapi.yml
  format: yaml
  label: SideShift API Pair API
  slug: sideshift-ai-pair-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-pair-api-openapi.yml
- filename: sideshift-ai-pairs-api-openapi.yml
  format: yaml
  label: SideShift API Pairs API
  slug: sideshift-ai-pairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-pairs-api-openapi.yml
- filename: sideshift-ai-permissions-api-openapi.yml
  format: yaml
  label: SideShift API Permissions API
  slug: sideshift-ai-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-permissions-api-openapi.yml
- filename: sideshift-ai-quotes-api-openapi.yml
  format: yaml
  label: SideShift API Quotes API
  slug: sideshift-ai-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-quotes-api-openapi.yml
- filename: sideshift-ai-recent-shifts-api-openapi.yml
  format: yaml
  label: SideShift API Recent Shifts API
  slug: sideshift-ai-recent-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-recent-shifts-api-openapi.yml
- filename: sideshift-ai-shifts-api-openapi.yml
  format: yaml
  label: SideShift API Shifts API
  slug: sideshift-ai-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-shifts-api-openapi.yml
- filename: sideshift-ai-xai-api-openapi.yml
  format: yaml
  label: SideShift API Xai API
  slug: sideshift-ai-xai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-xai-api-openapi.yml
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
  domain: sideshift.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 17:41:14 2027 GMT
  host: sideshift.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 17:41:14 2027 GMT
  host: docs.sideshift.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SideShift API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SideShift API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SideShift API
provider_slug: sideshift-ai
slug: sideshift-ai-domain-security
source_filename: sideshift-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sideshift.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:41:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.sideshift.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:41:14 2027 GMT\n  hsts: false\ndomains:\n- domain: sideshift.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sideshift-ai/security/sideshift-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Payments
- Non-custodial
---
