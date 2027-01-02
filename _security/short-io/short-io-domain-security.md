---
api_specs:
- filename: short-io-audit-api-openapi.yml
  format: yaml
  label: Short.io Audit API
  slug: short-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/short-io/openapi/short-io-audit-api-openapi.yml
- filename: short-io-domain-dns-api-openapi.yml
  format: yaml
  label: Short.io Domain DNS API
  slug: short-io-domain-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/short-io/openapi/short-io-domain-dns-api-openapi.yml
- filename: short-io-domains-api-openapi.yml
  format: yaml
  label: Short.io Domains API
  slug: short-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/short-io/openapi/short-io-domains-api-openapi.yml
- filename: short-io-link-bundles-api-openapi.yml
  format: yaml
  label: Short.io Link Bundles API
  slug: short-io-link-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/short-io/openapi/short-io-link-bundles-api-openapi.yml
- filename: short-io-link-duplication-api-openapi.yml
  format: yaml
  label: Short.io Link Duplication API
  slug: short-io-link-duplication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/short-io/openapi/short-io-link-duplication-api-openapi.yml
- filename: short-io-link-management-api-openapi.yml
  format: yaml
  label: Short.io Link Management API
  slug: short-io-link-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/short-io/openapi/short-io-link-management-api-openapi.yml
- filename: short-io-link-queries-api-openapi.yml
  format: yaml
  label: Short.io Link queries API
  slug: short-io-link-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/short-io/openapi/short-io-link-queries-api-openapi.yml
- filename: short-io-link-targeting-api-openapi.yml
  format: yaml
  label: Short.io Link Targeting API
  slug: short-io-link-targeting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/short-io/openapi/short-io-link-targeting-api-openapi.yml
- filename: short-io-organizations-api-openapi.yml
  format: yaml
  label: Short.io Organizations API
  slug: short-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/short-io/openapi/short-io-organizations-api-openapi.yml
- filename: short-io-posts-api-openapi.yml
  format: yaml
  label: Short.io Posts API
  slug: short-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/short-io/openapi/short-io-posts-api-openapi.yml
- filename: short-io-qr-codes-api-openapi.yml
  format: yaml
  label: Short.io QR Codes API
  slug: short-io-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/short-io/openapi/short-io-qr-codes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: short.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Jan 26 13:34:05 2027 GMT
  host: short.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 26 13:34:05 2027 GMT
  host: docs.short.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 26 13:34:05 2027 GMT
  host: api.short.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Short.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Short.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Short.io
provider_slug: short-io
slug: short-io-domain-security
source_filename: short-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: short.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 13:34:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.short.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 13:34:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.short.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 13:34:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: short.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com;\
  \ cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/short-io/security/short-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- URL Shortening
- Analytics
- QR Codes
- Enterprise
- Integration
---
