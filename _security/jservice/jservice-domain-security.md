---
api_specs:
- filename: jservice-categories-api-openapi.yml
  format: yaml
  label: jService Categories API
  slug: jservice-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jservice/openapi/jservice-categories-api-openapi.yml
- filename: jservice-clues-api-openapi.yml
  format: yaml
  label: jService Clues API
  slug: jservice-clues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jservice/openapi/jservice-clues-api-openapi.yml
- filename: jservice-moderation-api-openapi.yml
  format: yaml
  label: jService Moderation API
  slug: jservice-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jservice/openapi/jservice-moderation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jservice.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan  2 10:33:07 2027 GMT
  host: jservice.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: jService Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for jService, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: jService
provider_slug: jservice
slug: jservice-domain-security
source_filename: jservice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jservice.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 10:33:07 2027 GMT\n  hsts: null\ndomains:\n- domain: jservice.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jservice/security/jservice-domain-security.yml
summary_line: TLSv1.3
tags:
- Trivia
- Jeopardy
- Open Source
- Ruby
- Ruby on Rails
- Public APIs
---
