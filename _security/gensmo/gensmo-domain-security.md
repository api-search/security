---
api_specs:
- filename: gensmo-evaluations-api-openapi.yml
  format: yaml
  label: Gensmo Evaluations API
  slug: gensmo-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gensmo/openapi/gensmo-evaluations-api-openapi.yml
- filename: gensmo-feeds-api-openapi.yml
  format: yaml
  label: Gensmo Feeds API
  slug: gensmo-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gensmo/openapi/gensmo-feeds-api-openapi.yml
- filename: gensmo-tasks-api-openapi.yml
  format: yaml
  label: Gensmo Tasks API
  slug: gensmo-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gensmo/openapi/gensmo-tasks-api-openapi.yml
- filename: gensmo-users-api-openapi.yml
  format: yaml
  label: Gensmo Users API
  slug: gensmo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gensmo/openapi/gensmo-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gensmo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 10:49:29 2027 GMT
  host: gensmo.com
  hsts: false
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
- cert_expires: Jan 19 09:35:55 2027 GMT
  host: feedtool-api.gensmo.com
  hsts: false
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
name: Gensmo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gensmo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Gensmo
provider_slug: gensmo
slug: gensmo-domain-security
source_filename: gensmo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gensmo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 10:49:29 2027 GMT\n  hsts: false\n- host: feedtool-api.gensmo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 09:35:55 2027 GMT\n  hsts: false\ndomains:\n- domain: gensmo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gensmo/security/gensmo-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Fashion
- Artificial Intelligence
- Styling
- Virtual Try-On
---
