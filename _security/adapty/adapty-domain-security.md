---
api_specs:
- filename: adapty-access-levels-api-openapi.yml
  format: yaml
  label: Adapty Access Levels API
  slug: adapty-access-levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapty/openapi/adapty-access-levels-api-openapi.yml
- filename: adapty-integrations-api-openapi.yml
  format: yaml
  label: Adapty Integrations API
  slug: adapty-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapty/openapi/adapty-integrations-api-openapi.yml
- filename: adapty-paywalls-api-openapi.yml
  format: yaml
  label: Adapty Paywalls API
  slug: adapty-paywalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapty/openapi/adapty-paywalls-api-openapi.yml
- filename: adapty-profiles-api-openapi.yml
  format: yaml
  label: Adapty Profiles API
  slug: adapty-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapty/openapi/adapty-profiles-api-openapi.yml
- filename: adapty-purchases-api-openapi.yml
  format: yaml
  label: Adapty Purchases API
  slug: adapty-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapty/openapi/adapty-purchases-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adapty.io
  mta_sts: false
  mx: 8
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - atlassian
  - facebook
  - google
  - hubspot
  - slack
  - stripe
hosts:
- cert_expires: Feb  9 08:39:55 2027 GMT
  host: adapty.io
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
- cert_expires: Feb 18 00:03:24 2027 GMT
  host: api.adapty.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Adapty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adapty, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Adapty
provider_slug: adapty
slug: adapty-domain-security
source_filename: adapty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adapty.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:39:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.adapty.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 00:03:24 2027 GMT\n  hsts: null\ndomains:\n- domain: adapty.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n\
  \  - atlassian\n  - facebook\n  - google\n  - hubspot\n  - slack\n  - stripe\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adapty/security/adapty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Mobile
- Subscription
- In-App Purchases
- Paywalls
- Analytics
---
