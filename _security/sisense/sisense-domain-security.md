---
api_specs:
- filename: sisense-authentication-api-openapi.yml
  format: yaml
  label: Sisense Authentication API
  slug: sisense-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sisense/openapi/sisense-authentication-api-openapi.yml
- filename: sisense-dashboards-api-openapi.yml
  format: yaml
  label: Sisense Dashboards API
  slug: sisense-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sisense/openapi/sisense-dashboards-api-openapi.yml
- filename: sisense-data-security-api-openapi.yml
  format: yaml
  label: Sisense Data Security API
  slug: sisense-data-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sisense/openapi/sisense-data-security-api-openapi.yml
- filename: sisense-elasticubes-api-openapi.yml
  format: yaml
  label: Sisense Elasticubes API
  slug: sisense-elasticubes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sisense/openapi/sisense-elasticubes-api-openapi.yml
- filename: sisense-groups-api-openapi.yml
  format: yaml
  label: Sisense Groups API
  slug: sisense-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sisense/openapi/sisense-groups-api-openapi.yml
- filename: sisense-users-api-openapi.yml
  format: yaml
  label: Sisense Users API
  slug: sisense-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sisense/openapi/sisense-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sisense.com
  mta_sts: true
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - dropbox
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb  5 18:48:25 2027 GMT
  host: www.sisense.com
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
- cert_expires: Feb  2 16:30:30 2027 GMT
  host: developer.sisense.com
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Feb 11 06:56:50 2027 GMT
  host: dtdocs.sisense.com
  hsts: true
  hsts_max_age: 2592000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sisense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sisense, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Sisense
provider_slug: sisense
slug: sisense-domain-security
source_filename: sisense-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sisense.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 18:48:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.sisense.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 16:30:30 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: dtdocs.sisense.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 06:56:50 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: sisense.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  -\
  \ 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sisense/security/sisense-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Analytics
- Business Intelligence
- Dashboards
- Data Models
- Embedded Analytics
---
