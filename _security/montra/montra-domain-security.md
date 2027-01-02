---
api_specs:
- filename: montra-assets-api-openapi.yml
  format: yaml
  label: Montra Assets API
  slug: montra-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/montra/openapi/montra-assets-api-openapi.yml
- filename: montra-datasets-api-openapi.yml
  format: yaml
  label: Montra Datasets API
  slug: montra-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/montra/openapi/montra-datasets-api-openapi.yml
- filename: montra-runs-api-openapi.yml
  format: yaml
  label: Montra Runs API
  slug: montra-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/montra/openapi/montra-runs-api-openapi.yml
- filename: montra-workflows-api-openapi.yml
  format: yaml
  label: Montra Workflows API
  slug: montra-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/montra/openapi/montra-workflows-api-openapi.yml
- filename: montra-workspace-api-openapi.yml
  format: yaml
  label: Montra Workspace API
  slug: montra-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/montra/openapi/montra-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: montra.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 12:57:01 2027 GMT
  host: montra.com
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
name: Montra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Montra, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Montra
provider_slug: montra
slug: montra-domain-security
source_filename: montra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: montra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 12:57:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: montra.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/montra/security/montra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Generative AI
- Media
- Marketplace
---
