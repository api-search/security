---
api_specs:
- filename: democracy-works-authorities-api-openapi.yml
  format: yaml
  label: Democracy Works Authorities API
  slug: democracy-works-authorities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/democracy-works/openapi/democracy-works-authorities-api-openapi.yml
- filename: democracy-works-elections-api-openapi.yml
  format: yaml
  label: Democracy Works Elections API
  slug: democracy-works-elections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/democracy-works/openapi/democracy-works-elections-api-openapi.yml
- filename: democracy-works-exports-api-openapi.yml
  format: yaml
  label: Democracy Works Exports API
  slug: democracy-works-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/democracy-works/openapi/democracy-works-exports-api-openapi.yml
- filename: democracy-works-ballot-measures-api-openapi.yml
  format: yaml
  label: Democracy Works Ballot Measures API
  slug: democracy-works-ballot-measures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/democracy-works/openapi/democracy-works-ballot-measures-api-openapi.yml
- filename: democracy-works-candidates-api-openapi.yml
  format: yaml
  label: Democracy Works Candidates API
  slug: democracy-works-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/democracy-works/openapi/democracy-works-candidates-api-openapi.yml
- filename: democracy-works-contests-api-openapi.yml
  format: yaml
  label: Democracy Works Contests API
  slug: democracy-works-contests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/democracy-works/openapi/democracy-works-contests-api-openapi.yml
- filename: democracy-works-endorsements-api-openapi.yml
  format: yaml
  label: Democracy Works Endorsements API
  slug: democracy-works-endorsements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/democracy-works/openapi/democracy-works-endorsements-api-openapi.yml
- filename: democracy-works-voting-locations-api-openapi.yml
  format: yaml
  label: Democracy Works Voting Locations API
  slug: democracy-works-voting-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/democracy-works/openapi/democracy-works-voting-locations-api-openapi.yml
- filename: democracy-works-election-authorities-api-openapi.yml
  format: yaml
  label: Democracy Works Election Authorities API
  slug: democracy-works-election-authorities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/democracy-works/openapi/democracy-works-election-authorities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: democracy.works
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - twilio
hosts:
- cert_expires: Jan 25 17:15:50 2027 GMT
  host: www.democracy.works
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
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: data.democracy.works
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 06:23:42 2027 GMT
  host: developers.democracy.works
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
name: Democracy Works Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Democracy Works, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Democracy Works
provider_slug: democracy-works
slug: democracy-works-domain-security
source_filename: democracy-works-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.democracy.works\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:15:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: data.democracy.works\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\n- host: developers.democracy.works\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 06:23:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: democracy.works\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - twilio\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/democracy-works/security/democracy-works-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Civic Tech
- Elections
- Government
- Non-Profit
- Voter Information
- Voting
---
