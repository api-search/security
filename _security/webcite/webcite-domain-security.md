---
api_specs:
- filename: webcite-check-quotes-api-openapi.yml
  format: yaml
  label: Webcite Check quotes API
  slug: webcite-check-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-check-quotes-api-openapi.yml
- filename: webcite-figures-and-conflicts-api-openapi.yml
  format: yaml
  label: Webcite Figures and conflicts API
  slug: webcite-figures-and-conflicts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-figures-and-conflicts-api-openapi.yml
- filename: webcite-parse-documents-api-openapi.yml
  format: yaml
  label: Webcite Parse documents API
  slug: webcite-parse-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-parse-documents-api-openapi.yml
- filename: webcite-retained-sources-api-openapi.yml
  format: yaml
  label: Webcite Retained sources API
  slug: webcite-retained-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-retained-sources-api-openapi.yml
- filename: webcite-saved-citations-api-openapi.yml
  format: yaml
  label: Webcite Saved citations API
  slug: webcite-saved-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-saved-citations-api-openapi.yml
- filename: webcite-search-sources-api-openapi.yml
  format: yaml
  label: Webcite Search sources API
  slug: webcite-search-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-search-sources-api-openapi.yml
- filename: webcite-upload-api-openapi.yml
  format: yaml
  label: Webcite Upload API
  slug: webcite-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-upload-api-openapi.yml
- filename: webcite-verify-claims-api-openapi.yml
  format: yaml
  label: Webcite Verify claims API
  slug: webcite-verify-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-verify-claims-api-openapi.yml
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
  domain: webcite.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 17:58:26 2027 GMT
  host: webcite.co
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 26 11:42:01 2027 GMT
  host: api.webcite.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Webcite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Webcite, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Webcite
provider_slug: webcite
slug: webcite-domain-security
source_filename: webcite-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webcite.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:58:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.webcite.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:42:01 2027 GMT\n  hsts: null\ndomains:\n- domain: webcite.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webcite/security/webcite-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Fact Checking
- Document Parsing
- Evidence
---
