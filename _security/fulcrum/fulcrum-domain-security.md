---
api_specs:
- filename: fulcrum-audio-api-openapi.yml
  format: yaml
  label: Fulcrum Audio API
  slug: fulcrum-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-audio-api-openapi.yml
- filename: fulcrum-changesets-api-openapi.yml
  format: yaml
  label: Fulcrum Changesets API
  slug: fulcrum-changesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-changesets-api-openapi.yml
- filename: fulcrum-choice-lists-api-openapi.yml
  format: yaml
  label: Fulcrum Choice Lists API
  slug: fulcrum-choice-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-choice-lists-api-openapi.yml
- filename: fulcrum-classification-sets-api-openapi.yml
  format: yaml
  label: Fulcrum Classification Sets API
  slug: fulcrum-classification-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-classification-sets-api-openapi.yml
- filename: fulcrum-forms-api-openapi.yml
  format: yaml
  label: Fulcrum Forms API
  slug: fulcrum-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-forms-api-openapi.yml
- filename: fulcrum-layers-api-openapi.yml
  format: yaml
  label: Fulcrum Layers API
  slug: fulcrum-layers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-layers-api-openapi.yml
- filename: fulcrum-memberships-api-openapi.yml
  format: yaml
  label: Fulcrum Memberships API
  slug: fulcrum-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-memberships-api-openapi.yml
- filename: fulcrum-photos-api-openapi.yml
  format: yaml
  label: Fulcrum Photos API
  slug: fulcrum-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-photos-api-openapi.yml
- filename: fulcrum-projects-api-openapi.yml
  format: yaml
  label: Fulcrum Projects API
  slug: fulcrum-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-projects-api-openapi.yml
- filename: fulcrum-query-api-openapi.yml
  format: yaml
  label: Fulcrum Query API
  slug: fulcrum-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-query-api-openapi.yml
- filename: fulcrum-records-api-openapi.yml
  format: yaml
  label: Fulcrum Records API
  slug: fulcrum-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-records-api-openapi.yml
- filename: fulcrum-roles-api-openapi.yml
  format: yaml
  label: Fulcrum Roles API
  slug: fulcrum-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-roles-api-openapi.yml
- filename: fulcrum-signatures-api-openapi.yml
  format: yaml
  label: Fulcrum Signatures API
  slug: fulcrum-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-signatures-api-openapi.yml
- filename: fulcrum-videos-api-openapi.yml
  format: yaml
  label: Fulcrum Videos API
  slug: fulcrum-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-videos-api-openapi.yml
- filename: fulcrum-webhooks-api-openapi.yml
  format: yaml
  label: Fulcrum Webhooks API
  slug: fulcrum-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcrum/openapi/fulcrum-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fulcrumapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Mar  3 01:08:29 2027 GMT
  host: www.fulcrumapp.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 23:08:27 2027 GMT
  host: docs.fulcrumapp.com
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
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: api.fulcrumapp.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fulcrum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fulcrum, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Fulcrum
provider_slug: fulcrum
slug: fulcrum-domain-security
source_filename: fulcrum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fulcrumapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:08:29 2027 GMT\n  hsts: false\n- host: docs.fulcrumapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:08:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fulcrumapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: fulcrumapp.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\
  \n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fulcrum/security/fulcrum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data Collection
- Field Data
- Geospatial
- Process Management
- Mobile
---
