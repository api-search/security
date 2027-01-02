---
api_specs:
- filename: pollunit-com-options-api-openapi.yml
  format: yaml
  label: Pollunit Options API
  slug: pollunit-com-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollunit-com/openapi/pollunit-com-options-api-openapi.yml
- filename: pollunit-com-polls-api-openapi.yml
  format: yaml
  label: Pollunit Polls API
  slug: pollunit-com-polls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollunit-com/openapi/pollunit-com-polls-api-openapi.yml
- filename: pollunit-com-voters-api-openapi.yml
  format: yaml
  label: Pollunit Voters API
  slug: pollunit-com-voters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollunit-com/openapi/pollunit-com-voters-api-openapi.yml
- filename: pollunit-com-votes-api-openapi.yml
  format: yaml
  label: Pollunit Votes API
  slug: pollunit-com-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollunit-com/openapi/pollunit-com-votes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pollunit.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 18:01:55 2027 GMT
  host: pollunit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 14:27:21 2027 GMT
  host: api.pollunit.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pollunit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pollunit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pollunit
provider_slug: pollunit-com
slug: pollunit-com-domain-security
source_filename: pollunit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pollunit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 18:01:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.pollunit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 14:27:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pollunit.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/pollunit-com/security/pollunit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Polling
- Surveys
- Online Voting
- Software-as-a-Service
- Community
---
