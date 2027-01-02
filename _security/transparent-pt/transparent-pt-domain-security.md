---
api_specs:
- filename: transparent-pt-import-api-openapi.yml
  format: yaml
  label: TransparentCars Import API
  slug: transparent-pt-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transparent-pt/openapi/transparent-pt-import-api-openapi.yml
- filename: transparent-pt-inventory-api-openapi.yml
  format: yaml
  label: TransparentCars Inventory API
  slug: transparent-pt-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transparent-pt/openapi/transparent-pt-inventory-api-openapi.yml
- filename: transparent-pt-leads-api-openapi.yml
  format: yaml
  label: TransparentCars Leads API
  slug: transparent-pt-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transparent-pt/openapi/transparent-pt-leads-api-openapi.yml
- filename: transparent-pt-running-costs-api-openapi.yml
  format: yaml
  label: TransparentCars Running costs API
  slug: transparent-pt-running-costs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transparent-pt/openapi/transparent-pt-running-costs-api-openapi.yml
- filename: transparent-pt-valuation-api-openapi.yml
  format: yaml
  label: TransparentCars Valuation API
  slug: transparent-pt-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transparent-pt/openapi/transparent-pt-valuation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: transparent.pt
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 13:44:31 2027 GMT
  host: transparent.pt
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TransparentCars Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TransparentCars, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TransparentCars
provider_slug: transparent-pt
slug: transparent-pt-domain-security
source_filename: transparent-pt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transparent.pt\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:44:31 2027 GMT\n  hsts: null\ndomains:\n- domain: transparent.pt\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transparent-pt/security/transparent-pt-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
