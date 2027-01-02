---
api_specs:
- filename: mobilevalidate-com-account-api-openapi.yml
  format: yaml
  label: mobilevalidate-com Account API
  slug: mobilevalidate-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilevalidate-com/openapi/mobilevalidate-com-account-api-openapi.yml
- filename: mobilevalidate-com-catalog-api-openapi.yml
  format: yaml
  label: mobilevalidate-com Catalog API
  slug: mobilevalidate-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilevalidate-com/openapi/mobilevalidate-com-catalog-api-openapi.yml
- filename: mobilevalidate-com-jobs-api-openapi.yml
  format: yaml
  label: mobilevalidate-com Jobs API
  slug: mobilevalidate-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilevalidate-com/openapi/mobilevalidate-com-jobs-api-openapi.yml
- filename: mobilevalidate-com-keys-api-openapi.yml
  format: yaml
  label: mobilevalidate-com Keys API
  slug: mobilevalidate-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilevalidate-com/openapi/mobilevalidate-com-keys-api-openapi.yml
- filename: mobilevalidate-com-lookup-api-openapi.yml
  format: yaml
  label: mobilevalidate-com Lookup API
  slug: mobilevalidate-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilevalidate-com/openapi/mobilevalidate-com-lookup-api-openapi.yml
- filename: mobilevalidate-com-system-api-openapi.yml
  format: yaml
  label: mobilevalidate-com System API
  slug: mobilevalidate-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilevalidate-com/openapi/mobilevalidate-com-system-api-openapi.yml
- filename: mobilevalidate-com-webhooks-api-openapi.yml
  format: yaml
  label: mobilevalidate-com Webhooks API
  slug: mobilevalidate-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilevalidate-com/openapi/mobilevalidate-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: mobilevalidate.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 08:02:29 2027 GMT
  host: mobilevalidate.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 21 08:02:29 2027 GMT
  host: api.mobilevalidate.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: mobilevalidate-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mobilevalidate-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: mobilevalidate-com
provider_slug: mobilevalidate-com
slug: mobilevalidate-com-domain-security
source_filename: mobilevalidate-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mobilevalidate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 08:02:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.mobilevalidate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 08:02:29 2027 GMT\n  hsts: null\ndomains:\n- domain: mobilevalidate.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mobilevalidate-com/security/mobilevalidate-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Fraud Prevention
- Phone Validation
- Email Verification
- API Service
- Telecommunications
---
