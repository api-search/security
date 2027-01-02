---
api_specs:
- filename: asyncapi.md
  format: yaml
  label: AsyncAPI Specification
  slug: asyncapi-spec
  spec_type: AsyncAPI
  url: https://github.com/asyncapi/spec/blob/master/spec/asyncapi.md
- filename: asyncapi-bundle-api-openapi.yml
  format: yaml
  label: AsyncAPI Bundle API
  slug: asyncapi-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asyncapi/openapi/asyncapi-bundle-api-openapi.yml
- filename: asyncapi-convert-api-openapi.yml
  format: yaml
  label: AsyncAPI Convert API
  slug: asyncapi-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asyncapi/openapi/asyncapi-convert-api-openapi.yml
- filename: asyncapi-diff-api-openapi.yml
  format: yaml
  label: AsyncAPI Diff API
  slug: asyncapi-diff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asyncapi/openapi/asyncapi-diff-api-openapi.yml
- filename: asyncapi-generate-api-openapi.yml
  format: yaml
  label: AsyncAPI Generate API
  slug: asyncapi-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asyncapi/openapi/asyncapi-generate-api-openapi.yml
- filename: asyncapi-help-api-openapi.yml
  format: yaml
  label: AsyncAPI Help API
  slug: asyncapi-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asyncapi/openapi/asyncapi-help-api-openapi.yml
- filename: asyncapi-parse-api-openapi.yml
  format: yaml
  label: AsyncAPI Parse API
  slug: asyncapi-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asyncapi/openapi/asyncapi-parse-api-openapi.yml
- filename: asyncapi-validate-api-openapi.yml
  format: yaml
  label: AsyncAPI Validate API
  slug: asyncapi-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asyncapi/openapi/asyncapi-validate-api-openapi.yml
- filename: asyncapi-version-api-openapi.yml
  format: yaml
  label: AsyncAPI Version API
  slug: asyncapi-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asyncapi/openapi/asyncapi-version-api-openapi.yml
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
  domain: asyncapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 11 10:36:02 2027 GMT
  host: www.asyncapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 12:30:48 2027 GMT
  host: api.asyncapi.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AsyncAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AsyncAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: AsyncAPI
provider_slug: asyncapi
slug: asyncapi-domain-security
source_filename: asyncapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.asyncapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 10:36:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.asyncapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:30:48 2027 GMT\n  hsts: null\ndomains:\n- domain: asyncapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/asyncapi/security/asyncapi-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Event-Driven
- Linux Foundation
- Messaging
- Standards
- Specification
---
