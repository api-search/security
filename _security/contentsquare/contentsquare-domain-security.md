---
api_specs:
- filename: contentsquare-authentication-api-openapi.yml
  format: yaml
  label: Contentsquare Authentication API
  slug: contentsquare-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contentsquare/openapi/contentsquare-authentication-api-openapi.yml
- filename: contentsquare-exports-api-openapi.yml
  format: yaml
  label: Contentsquare Exports API
  slug: contentsquare-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contentsquare/openapi/contentsquare-exports-api-openapi.yml
- filename: contentsquare-fields-api-openapi.yml
  format: yaml
  label: Contentsquare Fields API
  slug: contentsquare-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contentsquare/openapi/contentsquare-fields-api-openapi.yml
- filename: contentsquare-runs-api-openapi.yml
  format: yaml
  label: Contentsquare Runs API
  slug: contentsquare-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contentsquare/openapi/contentsquare-runs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: contentsquare.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 24 00:51:30 2027 GMT
  host: contentsquare.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 22:09:54 2027 GMT
  host: docs.contentsquare.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 10:45:08 2027 GMT
  host: api.eu-west-1.production.contentsquare.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Contentsquare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Contentsquare, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Contentsquare
provider_slug: contentsquare
slug: contentsquare-domain-security
source_filename: contentsquare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: contentsquare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 00:51:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.contentsquare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 22:09:54 2027 GMT\n  hsts: false\n- host: api.eu-west-1.production.contentsquare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 10:45:08 2027 GMT\n  hsts: null\ndomains:\n- domain: contentsquare.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contentsquare/security/contentsquare-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Digital Experience Analytics
- Product Analytics
- Session Replay
- Heatmaps
- Customer Experience
- Conversion Optimization
- User Behavior
---
