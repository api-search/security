---
api_specs:
- filename: nextdoor-advertising-api-openapi.yml
  format: yaml
  label: Nextdoor Advertising API
  slug: nextdoor-advertising-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdoor/openapi/nextdoor-advertising-api-openapi.yml
- filename: nextdoor-conversions-api-openapi.yml
  format: yaml
  label: Nextdoor Conversions API
  slug: nextdoor-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdoor/openapi/nextdoor-conversions-api-openapi.yml
- filename: nextdoor-creatives-api-openapi.yml
  format: yaml
  label: Nextdoor Creatives API
  slug: nextdoor-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdoor/openapi/nextdoor-creatives-api-openapi.yml
- filename: nextdoor-posts-api-openapi.yml
  format: yaml
  label: Nextdoor Posts API
  slug: nextdoor-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdoor/openapi/nextdoor-posts-api-openapi.yml
- filename: nextdoor-search-api-openapi.yml
  format: yaml
  label: Nextdoor Search API
  slug: nextdoor-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdoor/openapi/nextdoor-search-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nextdoor.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - stripe
  - twilio
hosts:
- cert_expires: Jun 27 01:43:53 2027 GMT
  host: www.nextdoor.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 02:07:46 2027 GMT
  host: developer.nextdoor.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nextdoor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nextdoor, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nextdoor
provider_slug: nextdoor
slug: nextdoor-domain-security
source_filename: nextdoor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nextdoor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 01:43:53 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: developer.nextdoor.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 02:07:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nextdoor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n \
  \   published: false\n"
source_yaml_url: https://artifacts.apis.io/nextdoor/security/nextdoor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social
- Local
- Advertising
- Community
- Sharing
---
