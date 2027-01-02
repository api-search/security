---
api_specs:
- filename: businessportal-gr-companies-api-openapi.yml
  format: yaml
  label: GEMI General Commercial Registry (Greece) Companies API
  slug: businessportal-gr-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/businessportal-gr/openapi/businessportal-gr-companies-api-openapi.yml
- filename: businessportal-gr-companydocuments-api-openapi.yml
  format: yaml
  label: GEMI General Commercial Registry (Greece) Company Documents API
  slug: businessportal-gr-companydocuments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/businessportal-gr/openapi/businessportal-gr-companydocuments-api-openapi.yml
- filename: businessportal-gr-downloadfile-api-openapi.yml
  format: yaml
  label: GEMI General Commercial Registry (Greece) Download File API
  slug: businessportal-gr-downloadfile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/businessportal-gr/openapi/businessportal-gr-downloadfile-api-openapi.yml
- filename: businessportal-gr-metadata-api-openapi.yml
  format: yaml
  label: GEMI General Commercial Registry (Greece) Metadata API
  slug: businessportal-gr-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/businessportal-gr/openapi/businessportal-gr-metadata-api-openapi.yml
- filename: businessportal-gr-misc-api-openapi.yml
  format: yaml
  label: GEMI General Commercial Registry (Greece) Misc API
  slug: businessportal-gr-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/businessportal-gr/openapi/businessportal-gr-misc-api-openapi.yml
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
  domain: businessportal.gr
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 11:45:16 2027 GMT
  host: www.businessportal.gr
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 11:45:16 2027 GMT
  host: opendata.businessportal.gr
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 11:45:16 2027 GMT
  host: opendata-api.businessportal.gr
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GEMI General Commercial Registry (Greece) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GEMI General Commercial Registry (Greece), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GEMI General Commercial Registry (Greece)
provider_slug: businessportal-gr
slug: businessportal-gr-domain-security
source_filename: businessportal-gr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.businessportal.gr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 11:45:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: opendata.businessportal.gr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 11:45:16 2027 GMT\n  hsts: false\n- host: opendata-api.businessportal.gr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 11:45:16 2027 GMT\n  hsts: null\ndomains:\n- domain: businessportal.gr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/businessportal-gr/security/businessportal-gr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Business Registry
- Government
- Open Data
- Greece
- Company Data
- Public Sector
---
