---
api_specs:
- filename: scrapiq-io-analytics-api-openapi.yml
  format: yaml
  label: Scrapiq Analytics API
  slug: scrapiq-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapiq-io/openapi/scrapiq-io-analytics-api-openapi.yml
- filename: scrapiq-io-auth-api-openapi.yml
  format: yaml
  label: Scrapiq Auth API
  slug: scrapiq-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapiq-io/openapi/scrapiq-io-auth-api-openapi.yml
- filename: scrapiq-io-billing-api-openapi.yml
  format: yaml
  label: Scrapiq Billing API
  slug: scrapiq-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapiq-io/openapi/scrapiq-io-billing-api-openapi.yml
- filename: scrapiq-io-extraction-api-openapi.yml
  format: yaml
  label: Scrapiq Extraction API
  slug: scrapiq-io-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapiq-io/openapi/scrapiq-io-extraction-api-openapi.yml
- filename: scrapiq-io-info-api-openapi.yml
  format: yaml
  label: Scrapiq Info API
  slug: scrapiq-io-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapiq-io/openapi/scrapiq-io-info-api-openapi.yml
- filename: scrapiq-io-system-api-openapi.yml
  format: yaml
  label: Scrapiq System API
  slug: scrapiq-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapiq-io/openapi/scrapiq-io-system-api-openapi.yml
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
  domain: scrapiq.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: scrapiq.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''scrapiq.io'''
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scrapiq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scrapiq, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Scrapiq
provider_slug: scrapiq-io
slug: scrapiq-io-domain-security
source_filename: scrapiq-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrapiq.io\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''scrapiq.io'''\n  hsts: null\ndomains:\n- domain: scrapiq.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrapiq-io/security/scrapiq-io-domain-security.yml
summary_line: DMARC
tags:
- LLM
- RAG
- Open Source
- Extraction
---
