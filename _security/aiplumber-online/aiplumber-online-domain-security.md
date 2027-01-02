---
api_specs:
- filename: aiplumber-online-gta-api-openapi.yml
  format: yaml
  label: GTA AI Plumber Gta API
  slug: aiplumber-online-gta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiplumber-online/openapi/aiplumber-online-gta-api-openapi.yml
- filename: aiplumber-online-health-api-openapi.yml
  format: yaml
  label: GTA AI Plumber Health API
  slug: aiplumber-online-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiplumber-online/openapi/aiplumber-online-health-api-openapi.yml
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
  domain: aiplumber.online
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: aiplumber.online
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GTA AI Plumber Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GTA AI Plumber, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: GTA AI Plumber
provider_slug: aiplumber-online
slug: aiplumber-online-domain-security
source_filename: aiplumber-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aiplumber.online\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: aiplumber.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aiplumber-online/security/aiplumber-online-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Plumbing
- Artificial Intelligence
- Marketplace
- GTA
- Services
---
