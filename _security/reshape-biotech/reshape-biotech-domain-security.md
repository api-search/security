---
api_specs:
- filename: reshape-biotech-exports-api-openapi.yml
  format: yaml
  label: Reshape Biotech Exports API
  slug: reshape-biotech-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-exports-api-openapi.yml
- filename: reshape-biotech-groups-api-openapi.yml
  format: yaml
  label: Reshape Biotech Groups API
  slug: reshape-biotech-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-groups-api-openapi.yml
- filename: reshape-biotech-live-api-openapi.yml
  format: yaml
  label: Reshape Biotech Live API
  slug: reshape-biotech-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-live-api-openapi.yml
- filename: reshape-biotech-openapi-json-api-openapi.yml
  format: yaml
  label: Reshape Biotech Openapi.json API
  slug: reshape-biotech-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-openapi-json-api-openapi.yml
- filename: reshape-biotech-organisms-api-openapi.yml
  format: yaml
  label: Reshape Biotech Organisms API
  slug: reshape-biotech-organisms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-organisms-api-openapi.yml
- filename: reshape-biotech-ready-api-openapi.yml
  format: yaml
  label: Reshape Biotech Ready API
  slug: reshape-biotech-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-ready-api-openapi.yml
- filename: reshape-biotech-reshape-biotech-api-api-openapi.yml
  format: yaml
  label: Reshape Biotech Reshape Biotech API
  slug: reshape-biotech-reshape-biotech-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-reshape-biotech-api-api-openapi.yml
- filename: reshape-biotech-tags-api-openapi.yml
  format: yaml
  label: Reshape Biotech Tags API
  slug: reshape-biotech-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-tags-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reshapebiotech.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 18:08:48 2027 GMT
  host: reshapebiotech.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Reshape Biotech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reshape Biotech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Reshape Biotech
provider_slug: reshape-biotech
slug: reshape-biotech-domain-security
source_filename: reshape-biotech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reshapebiotech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:08:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: reshapebiotech.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reshape-biotech/security/reshape-biotech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Microbiology
- Lab Automation
- Artificial Intelligence
- Quality Control
- Imaging
- Incubator
- Agriculture
- Food and Beverage
---
