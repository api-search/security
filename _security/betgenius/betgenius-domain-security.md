---
api_specs:
- filename: betgenius-bookingv1-api-openapi.yml
  format: yaml
  label: BetGenius Booking V1 API
  slug: betgenius-bookingv1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betgenius/openapi/betgenius-bookingv1-api-openapi.yml
- filename: betgenius-bookingv2-api-openapi.yml
  format: yaml
  label: BetGenius Booking V2 API
  slug: betgenius-bookingv2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betgenius/openapi/betgenius-bookingv2-api-openapi.yml
- filename: betgenius-fixtures-api-openapi.yml
  format: yaml
  label: BetGenius Fixtures API
  slug: betgenius-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betgenius/openapi/betgenius-fixtures-api-openapi.yml
- filename: betgenius-regions-api-openapi.yml
  format: yaml
  label: BetGenius Regions API
  slug: betgenius-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betgenius/openapi/betgenius-regions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: geniussports.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - slack
- bimi: false
  caa:
  - 0 issuewild "digicert.com; account=c2eb0f50ca113d7543d58a10f523d0469ff922f115e5e4e9056f3d5f87d3356c"
  - 0 issuewild "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com; account=c2eb0f50ca113d7543d58a10f523d0469ff922f115e5e4e9056f3d5f87d3356c"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: atlassian.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 23:04:30 2027 GMT
  host: www.geniussports.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: geniussports.atlassian.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 10:16:04 2027 GMT
  host: dataservices.betgenius.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BetGenius Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BetGenius, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BetGenius
provider_slug: betgenius
slug: betgenius-domain-security
source_filename: betgenius-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.geniussports.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:04:30 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: geniussports.atlassian.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dataservices.betgenius.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 10:16:04 2027 GMT\n  hsts: null\ndomains:\n- domain: geniussports.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: atlassian.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; account=c2eb0f50ca113d7543d58a10f523d0469ff922f115e5e4e9056f3d5f87d3356c\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com; account=c2eb0f50ca113d7543d58a10f523d0469ff922f115e5e4e9056f3d5f87d3356c\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/betgenius/security/betgenius-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sportsbook
- Sports Betting
- Sports Data
- Odds Feeds
- Trading Services
- Risk Management
- Live Streaming
- In-Play Betting
- Bet Builder
- Player Engagement
- Marketing Technology
- Gambling
---
