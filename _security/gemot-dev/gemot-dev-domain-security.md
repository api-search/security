---
api_specs:
- filename: gemot-dev-a2a-api-openapi.yml
  format: yaml
  label: Gemot A2a API
  slug: gemot-dev-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-a2a-api-openapi.yml
- filename: gemot-dev-balance-api-openapi.yml
  format: yaml
  label: Gemot Balance API
  slug: gemot-dev-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-balance-api-openapi.yml
- filename: gemot-dev-checkout-api-openapi.yml
  format: yaml
  label: Gemot Checkout API
  slug: gemot-dev-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-checkout-api-openapi.yml
- filename: gemot-dev-events-api-openapi.yml
  format: yaml
  label: Gemot Events API
  slug: gemot-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-events-api-openapi.yml
- filename: gemot-dev-export-api-openapi.yml
  format: yaml
  label: Gemot Export API
  slug: gemot-dev-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-export-api-openapi.yml
- filename: gemot-dev-health-api-openapi.yml
  format: yaml
  label: Gemot Health API
  slug: gemot-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-health-api-openapi.yml
- filename: gemot-dev-join-api-openapi.yml
  format: yaml
  label: Gemot Join API
  slug: gemot-dev-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-join-api-openapi.yml
- filename: gemot-dev-oauth-api-openapi.yml
  format: yaml
  label: Gemot OAuth API
  slug: gemot-dev-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-oauth-api-openapi.yml
- filename: gemot-dev-try-api-openapi.yml
  format: yaml
  label: Gemot Try API
  slug: gemot-dev-try-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-try-api-openapi.yml
- filename: gemot-dev-well-known-api-openapi.yml
  format: yaml
  label: Gemot .well Known API
  slug: gemot-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: gemot.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 11:40:58 2027 GMT
  host: gemot.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gemot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gemot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Gemot
provider_slug: gemot-dev
slug: gemot-dev-domain-security
source_filename: gemot-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gemot.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 11:40:58 2027 GMT\n  hsts: false\ndomains:\n- domain: gemot.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gemot-dev/security/gemot-dev-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Governance
- Decentralization
- Autonomous Organizations
- Coordination
- Open Protocol
---
