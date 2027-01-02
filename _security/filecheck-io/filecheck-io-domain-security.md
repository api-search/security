---
api_specs:
- filename: filecheck-io-connectors-api-openapi.yml
  format: yaml
  label: Filecheck Connectors API
  slug: filecheck-io-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-connectors-api-openapi.yml
- filename: filecheck-io-destinations-api-openapi.yml
  format: yaml
  label: Filecheck Destinations API
  slug: filecheck-io-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-destinations-api-openapi.yml
- filename: filecheck-io-jobs-api-openapi.yml
  format: yaml
  label: Filecheck Jobs API
  slug: filecheck-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-jobs-api-openapi.yml
- filename: filecheck-io-optimize-presets-api-openapi.yml
  format: yaml
  label: Filecheck Optimize presets API
  slug: filecheck-io-optimize-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-optimize-presets-api-openapi.yml
- filename: filecheck-io-orders-api-openapi.yml
  format: yaml
  label: Filecheck Orders API
  slug: filecheck-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-orders-api-openapi.yml
- filename: filecheck-io-products-api-openapi.yml
  format: yaml
  label: Filecheck Products API
  slug: filecheck-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-products-api-openapi.yml
- filename: filecheck-io-profiles-api-openapi.yml
  format: yaml
  label: Filecheck Profiles API
  slug: filecheck-io-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-profiles-api-openapi.yml
- filename: filecheck-io-rules-api-openapi.yml
  format: yaml
  label: Filecheck Rules API
  slug: filecheck-io-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-rules-api-openapi.yml
- filename: filecheck-io-settings-api-openapi.yml
  format: yaml
  label: Filecheck Settings API
  slug: filecheck-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-settings-api-openapi.yml
- filename: filecheck-io-uploads-api-openapi.yml
  format: yaml
  label: Filecheck Uploads API
  slug: filecheck-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-uploads-api-openapi.yml
- filename: filecheck-io-webhooks-api-openapi.yml
  format: yaml
  label: Filecheck Webhooks API
  slug: filecheck-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-webhooks-api-openapi.yml
- filename: filecheck-io-workflows-api-openapi.yml
  format: yaml
  label: Filecheck Workflows API
  slug: filecheck-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: filecheck.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: filecheck.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Filecheck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Filecheck, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Filecheck
provider_slug: filecheck-io
slug: filecheck-io-domain-security
source_filename: filecheck-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: filecheck.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: filecheck.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/filecheck-io/security/filecheck-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Printing
- Preflight
- PDF
- File Validation
- E-Commerce
- MCP
- Web-to-Print
---
