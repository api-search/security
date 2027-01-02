---
api_specs:
- filename: localizejs-com-languages-api-openapi.yml
  format: yaml
  label: Localize Languages API
  slug: localizejs-com-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localizejs-com/openapi/localizejs-com-languages-api-openapi.yml
- filename: localizejs-com-projects-api-openapi.yml
  format: yaml
  label: Localize Projects API
  slug: localizejs-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localizejs-com/openapi/localizejs-com-projects-api-openapi.yml
- filename: localizejs-com-team-members-api-openapi.yml
  format: yaml
  label: Localize Team Members API
  slug: localizejs-com-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localizejs-com/openapi/localizejs-com-team-members-api-openapi.yml
- filename: localizejs-com-user-groups-api-openapi.yml
  format: yaml
  label: Localize User Groups API
  slug: localizejs-com-user-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localizejs-com/openapi/localizejs-com-user-groups-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: localizejs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - slack
hosts:
- cert_expires: Feb 11 04:18:18 2027 GMT
  host: localizejs.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 20 15:33:44 2027 GMT
  host: developers.localizejs.com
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
- cert_expires: Feb  5 14:07:31 2027 GMT
  host: api.localizejs.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Localize Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Localize, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Localize
provider_slug: localizejs-com
slug: localizejs-com-domain-security
source_filename: localizejs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: localizejs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 04:18:18 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: developers.localizejs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 15:33:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.localizejs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 14:07:31 2027 GMT\n  hsts: null\ndomains:\n- domain: localizejs.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/localizejs-com/security/localizejs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Localization
- Translation
- Software-as-a-Service
---
