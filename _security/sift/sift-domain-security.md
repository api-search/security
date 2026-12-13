---
api_specs:
- filename: sift-decisions-api-openapi.yml
  format: yaml
  label: Sift Decisions API
  slug: sift-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sift/openapi/sift-decisions-api-openapi.yml
- filename: sift-events-api-openapi.yml
  format: yaml
  label: Sift Events API
  slug: sift-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sift/openapi/sift-events-api-openapi.yml
- filename: sift-labels-api-openapi.yml
  format: yaml
  label: Sift Labels API
  slug: sift-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sift/openapi/sift-labels-api-openapi.yml
- filename: sift-psp-merchant-management-api-openapi.yml
  format: yaml
  label: Sift PSP Merchant Management API
  slug: sift-psp-merchant-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sift/openapi/sift-psp-merchant-management-api-openapi.yml
- filename: sift-score-api-openapi.yml
  format: yaml
  label: Sift Score API
  slug: sift-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sift/openapi/sift-score-api-openapi.yml
- filename: sift-verification-api-openapi.yml
  format: yaml
  label: Sift Verification API
  slug: sift-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sift/openapi/sift-verification-api-openapi.yml
- filename: sift-workflows-api-openapi.yml
  format: yaml
  label: Sift Workflows API
  slug: sift-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sift/openapi/sift-workflows-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:security@sift.com"
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: sift.com
  spf: true
hosts:
- cert_expires: Mar  2 11:56:24 2027 GMT
  host: sift.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: developers.sift.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: api.sift.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sift, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sift
provider_slug: sift
slug: sift-domain-security
source_filename: sift-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sift.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 11:56:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.sift.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sift.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sift.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:security@sift.com\"\n  - 0 issuewild \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sift/security/sift-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fraud Prevention
- Risk Management
- Trust and Safety
- Machine Learning
- Payment Fraud
- Account Takeover
- Chargebacks
- Digital Trust
---
