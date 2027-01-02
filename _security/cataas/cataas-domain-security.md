---
api_specs:
- filename: cataas-admin-api-openapi.yml
  format: yaml
  label: Cataas Admin API
  slug: cataas-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cataas/openapi/cataas-admin-api-openapi.yml
- filename: cataas-catalog-api-openapi.yml
  format: yaml
  label: Cataas Catalog API
  slug: cataas-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cataas/openapi/cataas-catalog-api-openapi.yml
- filename: cataas-cats-api-openapi.yml
  format: yaml
  label: Cataas Cats API
  slug: cataas-cats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cataas/openapi/cataas-cats-api-openapi.yml
- filename: cataas-upload-api-openapi.yml
  format: yaml
  label: Cataas Upload API
  slug: cataas-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cataas/openapi/cataas-upload-api-openapi.yml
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
  domain: cataas.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 17 08:40:53 2027 GMT
  host: cataas.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cataas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cataas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cataas
provider_slug: cataas
slug: cataas-domain-security
source_filename: cataas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cataas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 08:40:53 2027 GMT\n  hsts: null\ndomains:\n- domain: cataas.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cataas/security/cataas-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Animals
- Cats
- Image
- Open Source
- Public APIs
---
