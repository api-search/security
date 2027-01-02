---
api_specs:
- filename: wall-marketing-account-api-openapi.yml
  format: yaml
  label: Wall Marketing Account API
  slug: wall-marketing-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-account-api-openapi.yml
- filename: wall-marketing-bookings-api-openapi.yml
  format: yaml
  label: Wall Marketing Bookings API
  slug: wall-marketing-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-bookings-api-openapi.yml
- filename: wall-marketing-creatives-api-openapi.yml
  format: yaml
  label: Wall Marketing Creatives API
  slug: wall-marketing-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-creatives-api-openapi.yml
- filename: wall-marketing-quotes-api-openapi.yml
  format: yaml
  label: Wall Marketing Quotes API
  slug: wall-marketing-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-quotes-api-openapi.yml
- filename: wall-marketing-venues-api-openapi.yml
  format: yaml
  label: Wall Marketing Venues API
  slug: wall-marketing-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-venues-api-openapi.yml
- filename: wall-marketing-webhooks-api-openapi.yml
  format: yaml
  label: Wall Marketing Webhooks API
  slug: wall-marketing-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-webhooks-api-openapi.yml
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
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: wall.marketing
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 00:20:50 2027 GMT
  host: wall.marketing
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
- cert_expires: Feb  9 04:21:31 2027 GMT
  host: www.wall.marketing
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Wall Marketing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wall Marketing, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Wall Marketing
provider_slug: wall-marketing
slug: wall-marketing-domain-security
source_filename: wall-marketing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wall.marketing\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 00:20:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.wall.marketing\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 04:21:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wall.marketing\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wall-marketing/security/wall-marketing-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Advertising
- Digital Out Of Home
- Marketing
- Venue
---
