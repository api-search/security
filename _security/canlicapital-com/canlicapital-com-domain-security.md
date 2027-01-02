---
api_specs:
- filename: canlicapital-com-chain-api-openapi.yml
  format: yaml
  label: canlicapital-com Chain API
  slug: canlicapital-com-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canlicapital-com/openapi/canlicapital-com-chain-api-openapi.yml
- filename: canlicapital-com-keys-api-openapi.yml
  format: yaml
  label: canlicapital-com Keys API
  slug: canlicapital-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canlicapital-com/openapi/canlicapital-com-keys-api-openapi.yml
- filename: canlicapital-com-receipts-api-openapi.yml
  format: yaml
  label: canlicapital-com Receipts API
  slug: canlicapital-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canlicapital-com/openapi/canlicapital-com-receipts-api-openapi.yml
- filename: canlicapital-com-record-api-openapi.yml
  format: yaml
  label: canlicapital-com Record API
  slug: canlicapital-com-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canlicapital-com/openapi/canlicapital-com-record-api-openapi.yml
- filename: canlicapital-com-research-api-openapi.yml
  format: yaml
  label: canlicapital-com Research API
  slug: canlicapital-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canlicapital-com/openapi/canlicapital-com-research-api-openapi.yml
- filename: canlicapital-com-sleeves-api-openapi.yml
  format: yaml
  label: canlicapital-com Sleeves API
  slug: canlicapital-com-sleeves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canlicapital-com/openapi/canlicapital-com-sleeves-api-openapi.yml
- filename: canlicapital-com-status-api-openapi.yml
  format: yaml
  label: canlicapital-com Status API
  slug: canlicapital-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canlicapital-com/openapi/canlicapital-com-status-api-openapi.yml
- filename: canlicapital-com-trials-api-openapi.yml
  format: yaml
  label: canlicapital-com Trials API
  slug: canlicapital-com-trials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canlicapital-com/openapi/canlicapital-com-trials-api-openapi.yml
- filename: canlicapital-com-validate-api-openapi.yml
  format: yaml
  label: canlicapital-com Validate API
  slug: canlicapital-com-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canlicapital-com/openapi/canlicapital-com-validate-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: canlicapital.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 01:08:44 2027 GMT
  host: canlicapital.com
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
name: canlicapital-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for canlicapital-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: canlicapital-com
provider_slug: canlicapital-com
slug: canlicapital-com-domain-security
source_filename: canlicapital-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: canlicapital.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 01:08:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: canlicapital.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/canlicapital-com/security/canlicapital-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Data
- Artificial Intelligence
- Quantitative Tools
- Developer API
---
