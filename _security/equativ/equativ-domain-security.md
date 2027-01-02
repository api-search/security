---
api_specs:
- filename: equativ-deals-api-openapi.yml
  format: yaml
  label: Equativ Deals API
  slug: equativ-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equativ/openapi/equativ-deals-api-openapi.yml
- filename: equativ-regions-api-openapi.yml
  format: yaml
  label: Equativ Regions API
  slug: equativ-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equativ/openapi/equativ-regions-api-openapi.yml
- filename: equativ-semanticsegmentproviders-api-openapi.yml
  format: yaml
  label: Equativ Semanticsegmentproviders API
  slug: equativ-semanticsegmentproviders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equativ/openapi/equativ-semanticsegmentproviders-api-openapi.yml
- filename: equativ-semanticsegments-api-openapi.yml
  format: yaml
  label: Equativ Semanticsegments API
  slug: equativ-semanticsegments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equativ/openapi/equativ-semanticsegments-api-openapi.yml
- filename: equativ-states-api-openapi.yml
  format: yaml
  label: Equativ States API
  slug: equativ-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equativ/openapi/equativ-states-api-openapi.yml
- filename: equativ-videoadbreaktypes-api-openapi.yml
  format: yaml
  label: Equativ Videoadbreaktypes API
  slug: equativ-videoadbreaktypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equativ/openapi/equativ-videoadbreaktypes-api-openapi.yml
- filename: equativ-videoplacementtypes-api-openapi.yml
  format: yaml
  label: Equativ Videoplacementtypes API
  slug: equativ-videoplacementtypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equativ/openapi/equativ-videoplacementtypes-api-openapi.yml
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
  domain: equativ.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - notion
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: eqtv.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 20:26:19 2027 GMT
  host: equativ.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 23:59:59 2027 GMT
  host: help.equativ.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 12:14:51 2027 GMT
  host: demand-api.eqtv.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Equativ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Equativ, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Equativ
provider_slug: equativ
slug: equativ-domain-security
source_filename: equativ-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: equativ.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 20:26:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.equativ.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: demand-api.eqtv.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 12:14:51 2027 GMT\n  hsts: null\ndomains:\n- domain: equativ.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: eqtv.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/equativ/security/equativ-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Advertising
- Media
- Technology
- Retail
- Platform
---
