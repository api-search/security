---
api_specs:
- filename: vimeo-ott-analytics-api-openapi.yml
  format: yaml
  label: Vimeo OTT Analytics API
  slug: vimeo-ott-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimeo-ott/openapi/vimeo-ott-analytics-api-openapi.yml
- filename: vimeo-ott-authorizations-api-openapi.yml
  format: yaml
  label: Vimeo OTT Authorizations API
  slug: vimeo-ott-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimeo-ott/openapi/vimeo-ott-authorizations-api-openapi.yml
- filename: vimeo-ott-collections-api-openapi.yml
  format: yaml
  label: Vimeo OTT Collections API
  slug: vimeo-ott-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimeo-ott/openapi/vimeo-ott-collections-api-openapi.yml
- filename: vimeo-ott-customers-api-openapi.yml
  format: yaml
  label: Vimeo OTT Customers API
  slug: vimeo-ott-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimeo-ott/openapi/vimeo-ott-customers-api-openapi.yml
- filename: vimeo-ott-products-api-openapi.yml
  format: yaml
  label: Vimeo OTT Products API
  slug: vimeo-ott-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimeo-ott/openapi/vimeo-ott-products-api-openapi.yml
- filename: vimeo-ott-videos-api-openapi.yml
  format: yaml
  label: Vimeo OTT Videos API
  slug: vimeo-ott-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimeo-ott/openapi/vimeo-ott-videos-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "digicert.com"
  - 0 issuewild "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vimeo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - dropbox
  - facebook
  - google
  - hubspot
  - microsoft
  - notion
  - openai
  - stripe
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vhx.tv
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - dropbox
  - globalsign
  - google
hosts:
- cert_expires: Jan 30 14:03:19 2027 GMT
  host: vimeo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 02:49:16 2027 GMT
  host: dev.vhx.tv
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 16:30:08 2027 GMT
  host: api.vhx.tv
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vimeo OTT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vimeo OTT, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vimeo OTT
provider_slug: vimeo-ott
slug: vimeo-ott-domain-security
source_filename: vimeo-ott-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vimeo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 14:03:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.vhx.tv\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 02:49:16 2027 GMT\n  hsts: false\n- host: api.vhx.tv\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 16:30:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vimeo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"globalsign.com\"\n\
  \  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vhx.tv\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - dropbox\n  - globalsign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vimeo-ott/security/vimeo-ott-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- OTT
- Video
- SVOD
- Streaming
- Media
- Subscription
- VHX
---
