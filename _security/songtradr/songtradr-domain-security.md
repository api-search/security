---
api_specs:
- filename: songtradr-allowed-values-api-openapi.yml
  format: yaml
  label: Songtradr Allowed Values API
  slug: songtradr-allowed-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songtradr/openapi/songtradr-allowed-values-api-openapi.yml
- filename: songtradr-similarity-vector-controller-api-openapi.yml
  format: yaml
  label: Songtradr Similarity Vector Controller API
  slug: songtradr-similarity-vector-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songtradr/openapi/songtradr-similarity-vector-controller-api-openapi.yml
- filename: songtradr-user-api-openapi.yml
  format: yaml
  label: Songtradr User API
  slug: songtradr-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songtradr/openapi/songtradr-user-api-openapi.yml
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
  domain: songtradr.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: www.songtradr.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 14:17:15 2027 GMT
  host: api.songtradr.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Songtradr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Songtradr, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Songtradr
provider_slug: songtradr
slug: songtradr-domain-security
source_filename: songtradr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.songtradr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: false\n- host: api.songtradr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 14:17:15 2027 GMT\n  hsts: null\ndomains:\n- domain: songtradr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/songtradr/security/songtradr-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Music
- Music Licensing
- Sync Licensing
- Music Metadata
- Audio Tagging
- Semantic Search
- Machine Learning
- Media
- Entertainment
- Rights Management
- Audio
---
