---
api_specs:
- filename: paladinfi-com-health-api-openapi.yml
  format: yaml
  label: paladinfi-com Health API
  slug: paladinfi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paladinfi-com/openapi/paladinfi-com-health-api-openapi.yml
- filename: paladinfi-com-trust-check-api-openapi.yml
  format: yaml
  label: paladinfi-com Trust Check API
  slug: paladinfi-com-trust-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paladinfi-com/openapi/paladinfi-com-trust-check-api-openapi.yml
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
  domain: paladinfi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: paladinfi.com
  https: false
  https_record:
    present: false
- host: swap.paladinfi.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: paladinfi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for paladinfi-com, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: paladinfi-com
provider_slug: paladinfi-com
slug: paladinfi-com-domain-security
source_filename: paladinfi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: paladinfi.com\n  https_record:\n    present: false\n  https: false\n- host: swap.paladinfi.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: paladinfi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paladinfi-com/security/paladinfi-com-domain-security.yml
summary_line: DMARC
tags:
- Company
- DeFi
- Artificial Intelligence
- Infrastructure
- Finance
- Base
---
