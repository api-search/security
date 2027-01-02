---
api_specs:
- filename: catalog-guard-api-catalog-api-openapi.yml
  format: yaml
  label: Catalog Guard API Catalog API
  slug: catalog-guard-api-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catalog-guard-api/openapi/catalog-guard-api-catalog-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workers.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  5 18:09:29 2027 GMT
  host: catalogguard.noahcortezj-c.workers.dev
  hsts: false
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
name: Catalog Guard API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Catalog Guard API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Catalog Guard API
provider_slug: catalog-guard-api
slug: catalog-guard-api-domain-security
source_filename: catalog-guard-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: catalogguard.noahcortezj-c.workers.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 18:09:29 2027 GMT\n  hsts: false\ndomains:\n- domain: workers.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/catalog-guard-api/security/catalog-guard-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Commerce
- Catalog Validation
- Shopify
- Data Quality
- CSV validation
- Product Data QA
- Data Preflight
- Data Validation
- Retail
---
