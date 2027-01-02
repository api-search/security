---
api_specs:
- filename: pickfu-com-api-keys-api-openapi.yml
  format: yaml
  label: PickFu Api Keys API
  slug: pickfu-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-api-keys-api-openapi.yml
- filename: pickfu-com-help-api-openapi.yml
  format: yaml
  label: PickFu Help API
  slug: pickfu-com-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-help-api-openapi.yml
- filename: pickfu-com-media-api-openapi.yml
  format: yaml
  label: PickFu Media API
  slug: pickfu-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-media-api-openapi.yml
- filename: pickfu-com-playbooks-api-openapi.yml
  format: yaml
  label: PickFu Playbooks API
  slug: pickfu-com-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-playbooks-api-openapi.yml
- filename: pickfu-com-projects-api-openapi.yml
  format: yaml
  label: PickFu Projects API
  slug: pickfu-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-projects-api-openapi.yml
- filename: pickfu-com-responses-api-openapi.yml
  format: yaml
  label: PickFu Responses API
  slug: pickfu-com-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-responses-api-openapi.yml
- filename: pickfu-com-semantic-search-api-openapi.yml
  format: yaml
  label: PickFu Semantic Search API
  slug: pickfu-com-semantic-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-semantic-search-api-openapi.yml
- filename: pickfu-com-surveys-api-openapi.yml
  format: yaml
  label: PickFu Surveys API
  slug: pickfu-com-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-surveys-api-openapi.yml
- filename: pickfu-com-tags-api-openapi.yml
  format: yaml
  label: PickFu Tags API
  slug: pickfu-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-tags-api-openapi.yml
- filename: pickfu-com-templates-api-openapi.yml
  format: yaml
  label: PickFu Templates API
  slug: pickfu-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-templates-api-openapi.yml
- filename: pickfu-com-traits-api-openapi.yml
  format: yaml
  label: PickFu Traits API
  slug: pickfu-com-traits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-traits-api-openapi.yml
- filename: pickfu-com-users-api-openapi.yml
  format: yaml
  label: PickFu Users API
  slug: pickfu-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pickfu.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 24 02:30:00 2027 GMT
  host: pickfu.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 10:19:46 2027 GMT
  host: www.pickfu.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 10:19:46 2027 GMT
  host: api.pickfu.com
  hsts: true
  hsts_max_age: 0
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
name: PickFu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PickFu, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PickFu
provider_slug: pickfu-com
slug: pickfu-com-domain-security
source_filename: pickfu-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pickfu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 02:30:00 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: www.pickfu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 10:19:46 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: api.pickfu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 10:19:46 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: pickfu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pickfu-com/security/pickfu-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Consumer Research
- Marketing
- Artificial Intelligence
- Surveys
- Real People
---
