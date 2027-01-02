---
api_specs:
- filename: veriff-attempts-api-openapi.yml
  format: yaml
  label: Veriff Attempts API
  slug: veriff-attempts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veriff/openapi/veriff-attempts-api-openapi.yml
- filename: veriff-decisions-api-openapi.yml
  format: yaml
  label: Veriff Decisions API
  slug: veriff-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veriff/openapi/veriff-decisions-api-openapi.yml
- filename: veriff-media-api-openapi.yml
  format: yaml
  label: Veriff Media API
  slug: veriff-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veriff/openapi/veriff-media-api-openapi.yml
- filename: veriff-persons-api-openapi.yml
  format: yaml
  label: Veriff Persons API
  slug: veriff-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veriff/openapi/veriff-persons-api-openapi.yml
- filename: veriff-sessions-api-openapi.yml
  format: yaml
  label: Veriff Sessions API
  slug: veriff-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veriff/openapi/veriff-sessions-api-openapi.yml
- filename: veriff-watchlist-api-openapi.yml
  format: yaml
  label: Veriff Watchlist API
  slug: veriff-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veriff/openapi/veriff-watchlist-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: veriff.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - miro
  - postman
  - stripe
hosts:
- cert_expires: Mar  2 14:23:52 2027 GMT
  host: www.veriff.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 16:43:09 2027 GMT
  host: devdocs.veriff.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: stationapi.veriff.com
  hsts: null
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
name: Veriff Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veriff, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Veriff
provider_slug: veriff
slug: veriff-domain-security
source_filename: veriff-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.veriff.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 14:23:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: devdocs.veriff.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 16:43:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: stationapi.veriff.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: veriff.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue\
  \ \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veriff/security/veriff-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- KYC
- Identity Verification
- Biometrics
- Fraud Prevention
- AML
- Software-as-a-Service
---
