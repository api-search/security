---
api_specs:
- filename: standards-new-documents-api-openapi.yml
  format: yaml
  label: Standards Documents API
  slug: standards-new-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standards-new/openapi/standards-new-documents-api-openapi.yml
- filename: standards-new-files-api-openapi.yml
  format: yaml
  label: Standards Files API
  slug: standards-new-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standards-new/openapi/standards-new-files-api-openapi.yml
- filename: standards-new-records-api-openapi.yml
  format: yaml
  label: Standards Records API
  slug: standards-new-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standards-new/openapi/standards-new-records-api-openapi.yml
- filename: standards-new-schema-api-openapi.yml
  format: yaml
  label: Standards Schema API
  slug: standards-new-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standards-new/openapi/standards-new-schema-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: standards.new
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 00:33:07 2027 GMT
  host: standards.new
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 13:03:12 2027 GMT
  host: api.standards.new
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Standards Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Standards, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Standards
provider_slug: standards-new
slug: standards-new-domain-security
source_filename: standards-new-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: standards.new\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 00:33:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.standards.new\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 13:03:12 2027 GMT\n  hsts: null\ndomains:\n- domain: standards.new\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/standards-new/security/standards-new-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Collaboration
- Workspace
- Financial Services
- Productivity
---
