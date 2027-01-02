---
api_specs:
- filename: extcord-io-benchmark-api-openapi.yml
  format: yaml
  label: Extcord Benchmark API
  slug: extcord-io-benchmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-benchmark-api-openapi.yml
- filename: extcord-io-h-api-openapi.yml
  format: yaml
  label: Extcord H API
  slug: extcord-io-h-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-h-api-openapi.yml
- filename: extcord-io-llms-full-txt-api-openapi.yml
  format: yaml
  label: Extcord Llms Full.txt API
  slug: extcord-io-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-llms-full-txt-api-openapi.yml
- filename: extcord-io-llms-txt-api-openapi.yml
  format: yaml
  label: Extcord Llms.txt API
  slug: extcord-io-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-llms-txt-api-openapi.yml
- filename: extcord-io-ops-api-openapi.yml
  format: yaml
  label: Extcord Ops API
  slug: extcord-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-ops-api-openapi.yml
- filename: extcord-io-pipelines-api-openapi.yml
  format: yaml
  label: Extcord Pipelines API
  slug: extcord-io-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-pipelines-api-openapi.yml
- filename: extcord-io-privacy-api-openapi.yml
  format: yaml
  label: Extcord Privacy API
  slug: extcord-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-privacy-api-openapi.yml
- filename: extcord-io-recipes-api-openapi.yml
  format: yaml
  label: Extcord Recipes API
  slug: extcord-io-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-recipes-api-openapi.yml
- filename: extcord-io-types-api-openapi.yml
  format: yaml
  label: Extcord Types API
  slug: extcord-io-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-types-api-openapi.yml
- filename: extcord-io-well-known-api-openapi.yml
  format: yaml
  label: Extcord .well Known API
  slug: extcord-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-well-known-api-openapi.yml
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
  domain: extcord.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: extcord.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''extcord.io'''
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Extcord Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Extcord, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Extcord
provider_slug: extcord-io
slug: extcord-io-domain-security
source_filename: extcord-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: extcord.io\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''extcord.io'''\n  hsts: null\ndomains:\n- domain: extcord.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/extcord-io/security/extcord-io-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Artificial Intelligence
- Gateways
- Utility
- Agents
- Automation
- Company
---
