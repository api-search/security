---
api_specs:
- filename: kahvetabela-com-agent-api-openapi.yml
  format: yaml
  label: Kahve Tabela Agent API
  slug: kahvetabela-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kahvetabela-com/openapi/kahvetabela-com-agent-api-openapi.yml
- filename: kahvetabela-com-locations-api-openapi.yml
  format: yaml
  label: Kahve Tabela Locations API
  slug: kahvetabela-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kahvetabela-com/openapi/kahvetabela-com-locations-api-openapi.yml
- filename: kahvetabela-com-nearby-api-openapi.yml
  format: yaml
  label: Kahve Tabela Nearby API
  slug: kahvetabela-com-nearby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kahvetabela-com/openapi/kahvetabela-com-nearby-api-openapi.yml
- filename: kahvetabela-com-partners-api-openapi.yml
  format: yaml
  label: Kahve Tabela Partners API
  slug: kahvetabela-com-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kahvetabela-com/openapi/kahvetabela-com-partners-api-openapi.yml
- filename: kahvetabela-com-place-audio-api-openapi.yml
  format: yaml
  label: Kahve Tabela Place Audio API
  slug: kahvetabela-com-place-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kahvetabela-com/openapi/kahvetabela-com-place-audio-api-openapi.yml
- filename: kahvetabela-com-place-media-api-openapi.yml
  format: yaml
  label: Kahve Tabela Place Media API
  slug: kahvetabela-com-place-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kahvetabela-com/openapi/kahvetabela-com-place-media-api-openapi.yml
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
  domain: kahvetabela.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  4 08:14:12 2027 GMT
  host: kahvetabela.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kahve Tabela Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kahve Tabela, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kahve Tabela
provider_slug: kahvetabela-com
slug: kahvetabela-com-domain-security
source_filename: kahvetabela-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kahvetabela.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 08:14:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kahvetabela.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kahvetabela-com/security/kahvetabela-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cultural Heritage
- Mapping
- Open Data
- Turkey
- Travel
---
