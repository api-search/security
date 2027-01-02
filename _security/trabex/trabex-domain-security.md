---
api_specs:
- filename: trabex-aes-filing-api-openapi.yml
  format: yaml
  label: Trabex AES Filing API
  slug: trabex-aes-filing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trabex/openapi/trabex-aes-filing-api-openapi.yml
- filename: trabex-companies-api-openapi.yml
  format: yaml
  label: Trabex Companies API
  slug: trabex-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trabex/openapi/trabex-companies-api-openapi.yml
- filename: trabex-documents-api-openapi.yml
  format: yaml
  label: Trabex Documents API
  slug: trabex-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trabex/openapi/trabex-documents-api-openapi.yml
- filename: trabex-screening-api-openapi.yml
  format: yaml
  label: Trabex Screening API
  slug: trabex-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trabex/openapi/trabex-screening-api-openapi.yml
- filename: trabex-shipments-api-openapi.yml
  format: yaml
  label: Trabex Shipments API
  slug: trabex-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trabex/openapi/trabex-shipments-api-openapi.yml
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
  domain: trabex.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - microsoft
  - postman
hosts:
- cert_expires: May 22 07:08:57 2027 GMT
  host: trabex.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 07:45:00 2027 GMT
  host: apidocs.trabex.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 15:06:42 2027 GMT
  host: api.trabex.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trabex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trabex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Trabex
provider_slug: trabex
slug: trabex-domain-security
source_filename: trabex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trabex.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 07:08:57 2027 GMT\n  hsts: false\n- host: apidocs.trabex.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 07:45:00 2027 GMT\n  hsts: null\n- host: api.trabex.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 15:06:42 2027 GMT\n  hsts: null\ndomains:\n- domain: trabex.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - microsoft\n  - postman\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trabex/security/trabex-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Compliance
- Export Control
- Logistics
- Restricted Party Screening
- Shipment Management
- Trade Compliance
---
