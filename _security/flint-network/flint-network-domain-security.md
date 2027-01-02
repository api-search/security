---
api_specs:
- filename: flint-network-agent-passport-api-openapi.yml
  format: yaml
  label: FLINT Network Agent Passport API
  slug: flint-network-agent-passport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flint-network/openapi/flint-network-agent-passport-api-openapi.yml
- filename: flint-network-agent-sessions-api-openapi.yml
  format: yaml
  label: FLINT Network Agent Sessions API
  slug: flint-network-agent-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flint-network/openapi/flint-network-agent-sessions-api-openapi.yml
- filename: flint-network-outcome-feedback-api-openapi.yml
  format: yaml
  label: FLINT Network Outcome Feedback API
  slug: flint-network-outcome-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flint-network/openapi/flint-network-outcome-feedback-api-openapi.yml
- filename: flint-network-scout-credits-api-openapi.yml
  format: yaml
  label: FLINT Network Scout Credits API
  slug: flint-network-scout-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flint-network/openapi/flint-network-scout-credits-api-openapi.yml
- filename: flint-network-trust-graph-api-openapi.yml
  format: yaml
  label: FLINT Network Trust Graph API
  slug: flint-network-trust-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flint-network/openapi/flint-network-trust-graph-api-openapi.yml
- filename: flint-network-verification-records-api-openapi.yml
  format: yaml
  label: FLINT Network Verification Records API
  slug: flint-network-verification-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flint-network/openapi/flint-network-verification-records-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flint.network
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 13:57:31 2027 GMT
  host: flint.network
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FLINT Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FLINT Network, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: FLINT Network
provider_slug: flint-network
slug: flint-network-domain-security
source_filename: flint-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flint.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 13:57:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: flint.network\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flint-network/security/flint-network-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Fraud Prevention
- Compliance
- Agentic Commerce
- Real-Time
---
