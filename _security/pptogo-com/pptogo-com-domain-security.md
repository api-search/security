---
api_specs:
- filename: pptogo-com-campaigns-api-openapi.yml
  format: yaml
  label: PPToGo Campaigns API
  slug: pptogo-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-campaigns-api-openapi.yml
- filename: pptogo-com-earnings-api-openapi.yml
  format: yaml
  label: PPToGo Earnings API
  slug: pptogo-com-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-earnings-api-openapi.yml
- filename: pptogo-com-products-api-openapi.yml
  format: yaml
  label: PPToGo Products API
  slug: pptogo-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-products-api-openapi.yml
- filename: pptogo-com-profiles-api-openapi.yml
  format: yaml
  label: PPToGo Profiles API
  slug: pptogo-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-profiles-api-openapi.yml
- filename: pptogo-com-tracking-links-api-openapi.yml
  format: yaml
  label: PPToGo Tracking Links API
  slug: pptogo-com-tracking-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-tracking-links-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pptogo.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 23:50:30 2027 GMT
  host: pptogo.com
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PPToGo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PPToGo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PPToGo
provider_slug: pptogo-com
slug: pptogo-com-domain-security
source_filename: pptogo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pptogo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:50:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: pptogo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pptogo-com/security/pptogo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Affiliates
- Commerce
- Platform
- Creators
---
