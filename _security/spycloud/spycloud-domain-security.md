---
api_specs:
- filename: spycloud-breach-api-openapi.yml
  format: yaml
  label: SpyCloud Breach API
  slug: spycloud-breach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spycloud/openapi/spycloud-breach-api-openapi.yml
- filename: spycloud-check-api-openapi.yml
  format: yaml
  label: SpyCloud Check API
  slug: spycloud-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spycloud/openapi/spycloud-check-api-openapi.yml
- filename: spycloud-compass-api-openapi.yml
  format: yaml
  label: SpyCloud Compass API
  slug: spycloud-compass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spycloud/openapi/spycloud-compass-api-openapi.yml
- filename: spycloud-data-api-openapi.yml
  format: yaml
  label: SpyCloud Data API
  slug: spycloud-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spycloud/openapi/spycloud-data-api-openapi.yml
- filename: spycloud-query-api-openapi.yml
  format: yaml
  label: SpyCloud Query API
  slug: spycloud-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spycloud/openapi/spycloud-query-api-openapi.yml
- filename: spycloud-stats-api-openapi.yml
  format: yaml
  label: SpyCloud Stats API
  slug: spycloud-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spycloud/openapi/spycloud-stats-api-openapi.yml
- filename: spycloud-watchlist-api-openapi.yml
  format: yaml
  label: SpyCloud Watchlist API
  slug: spycloud-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spycloud/openapi/spycloud-watchlist-api-openapi.yml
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
  domain: spycloud.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - openai
  - postman
  - slack
  - stripe
- bimi: false
  caa:
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spycloud.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  4 15:15:48 2027 GMT
  host: spycloud.com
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
- cert_expires: Feb 15 23:56:00 2027 GMT
  host: docs.spycloud.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: May 19 23:59:59 2027 GMT
  host: api.spycloud.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SpyCloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpyCloud, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SpyCloud
provider_slug: spycloud
slug: spycloud-domain-security
source_filename: spycloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spycloud.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 15:15:48 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.spycloud.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 23:56:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.spycloud.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: spycloud.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\
  \n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - openai\n  - postman\n  - slack\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: spycloud.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spycloud/security/spycloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cybersecurity
- Threat Intelligence
- Identity
- Fraud Prevention
- Account Takeover
- Dark Web
- Breach Data
- Malware
- Authentication
- Security
---
