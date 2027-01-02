---
api_specs:
- filename: bringnoise-com-blog-api-openapi.yml
  format: yaml
  label: Noise Blog API
  slug: bringnoise-com-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-blog-api-openapi.yml
- filename: bringnoise-com-discover-api-openapi.yml
  format: yaml
  label: Noise Discover API
  slug: bringnoise-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-discover-api-openapi.yml
- filename: bringnoise-com-episodes-api-openapi.yml
  format: yaml
  label: Noise Episodes API
  slug: bringnoise-com-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-episodes-api-openapi.yml
- filename: bringnoise-com-people-api-openapi.yml
  format: yaml
  label: Noise People API
  slug: bringnoise-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-people-api-openapi.yml
- filename: bringnoise-com-shows-api-openapi.yml
  format: yaml
  label: Noise Shows API
  slug: bringnoise-com-shows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-shows-api-openapi.yml
- filename: bringnoise-com-topics-api-openapi.yml
  format: yaml
  label: Noise Topics API
  slug: bringnoise-com-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-topics-api-openapi.yml
- filename: bringnoise-com-transcripts-api-openapi.yml
  format: yaml
  label: Noise Transcripts API
  slug: bringnoise-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-transcripts-api-openapi.yml
- filename: bringnoise-com-votes-api-openapi.yml
  format: yaml
  label: Noise Votes API
  slug: bringnoise-com-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-votes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bringnoise.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 23:25:03 2027 GMT
  host: bringnoise.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Noise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Noise, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Noise
provider_slug: bringnoise-com
slug: bringnoise-com-domain-security
source_filename: bringnoise-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bringnoise.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:25:03 2027 GMT\n  hsts: false\ndomains:\n- domain: bringnoise.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bringnoise-com/security/bringnoise-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Podcasts
- Audience Engagement
- Community
- Free Platform
---
