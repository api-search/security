---
api_specs:
- filename: us-house-of-representatives-bills-api-openapi.yml
  format: yaml
  label: US House of Representatives Bills API
  slug: us-house-of-representatives-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-house-of-representatives/openapi/us-house-of-representatives-bills-api-openapi.yml
- filename: us-house-of-representatives-committees-api-openapi.yml
  format: yaml
  label: US House of Representatives Committees API
  slug: us-house-of-representatives-committees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-house-of-representatives/openapi/us-house-of-representatives-committees-api-openapi.yml
- filename: us-house-of-representatives-members-api-openapi.yml
  format: yaml
  label: US House of Representatives Members API
  slug: us-house-of-representatives-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-house-of-representatives/openapi/us-house-of-representatives-members-api-openapi.yml
- filename: us-house-of-representatives-nominations-api-openapi.yml
  format: yaml
  label: US House of Representatives Nominations API
  slug: us-house-of-representatives-nominations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-house-of-representatives/openapi/us-house-of-representatives-nominations-api-openapi.yml
- filename: us-house-of-representatives-treaties-api-openapi.yml
  format: yaml
  label: US House of Representatives Treaties API
  slug: us-house-of-representatives-treaties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-house-of-representatives/openapi/us-house-of-representatives-treaties-api-openapi.yml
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
  domain: propublica.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - globalsign
  - google
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: loc.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - google
  - microsoft
  - openai
  - webex
hosts:
- cert_expires: Feb  1 23:30:39 2027 GMT
  host: projects.propublica.org
  hsts: null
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
- cert_expires: Mar  8 10:43:28 2027 GMT
  host: www.loc.gov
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
- cert_expires: Feb 24 11:21:20 2027 GMT
  host: api.congress.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: US House of Representatives Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US House of Representatives, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: US House of Representatives
provider_slug: us-house-of-representatives
slug: us-house-of-representatives-domain-security
source_filename: us-house-of-representatives-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: projects.propublica.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:30:39 2027 GMT\n  hsts: null\n- host: www.loc.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 10:43:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.congress.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:21:20 2027 GMT\n  hsts: null\ndomains:\n- domain: propublica.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n\
  \  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: loc.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/us-house-of-representatives/security/us-house-of-representatives-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Legislation
- Congress
- Legislative
- Bills
- Members
- Committees
---
