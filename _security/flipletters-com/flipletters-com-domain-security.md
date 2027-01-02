---
api_specs:
- filename: flipletters-com-discovery-api-openapi.yml
  format: yaml
  label: FlipLetters Discovery API
  slug: flipletters-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipletters-com/openapi/flipletters-com-discovery-api-openapi.yml
- filename: flipletters-com-keys-api-openapi.yml
  format: yaml
  label: FlipLetters Keys API
  slug: flipletters-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipletters-com/openapi/flipletters-com-keys-api-openapi.yml
- filename: flipletters-com-postiz-api-openapi.yml
  format: yaml
  label: FlipLetters Postiz API
  slug: flipletters-com-postiz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipletters-com/openapi/flipletters-com-postiz-api-openapi.yml
- filename: flipletters-com-render-api-openapi.yml
  format: yaml
  label: FlipLetters Render API
  slug: flipletters-com-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipletters-com/openapi/flipletters-com-render-api-openapi.yml
- filename: flipletters-com-teams-api-openapi.yml
  format: yaml
  label: FlipLetters Teams API
  slug: flipletters-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipletters-com/openapi/flipletters-com-teams-api-openapi.yml
- filename: flipletters-com-workspaces-api-openapi.yml
  format: yaml
  label: FlipLetters Workspaces API
  slug: flipletters-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipletters-com/openapi/flipletters-com-workspaces-api-openapi.yml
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
  domain: flipletters.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 24 01:59:19 2027 GMT
  host: flipletters.com
  hsts: true
  hsts_max_age: 31556926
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
- cert_expires: Feb 24 01:59:19 2027 GMT
  host: app.flipletters.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FlipLetters Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlipLetters, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FlipLetters
provider_slug: flipletters-com
slug: flipletters-com-domain-security
source_filename: flipletters-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flipletters.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 01:59:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: app.flipletters.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 01:59:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flipletters.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flipletters-com/security/flipletters-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Animation
- Web App
- Split-Flap
- Flip-Dot
- Free
- Premium
---
