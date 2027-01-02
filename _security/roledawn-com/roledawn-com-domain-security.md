---
api_specs:
- filename: roledawn-com-apps-api-openapi.yml
  format: yaml
  label: RoleDawn Apps API
  slug: roledawn-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roledawn-com/openapi/roledawn-com-apps-api-openapi.yml
- filename: roledawn-com-jobs-api-openapi.yml
  format: yaml
  label: RoleDawn Jobs API
  slug: roledawn-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roledawn-com/openapi/roledawn-com-jobs-api-openapi.yml
- filename: roledawn-com-signals-api-openapi.yml
  format: yaml
  label: RoleDawn Signals API
  slug: roledawn-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roledawn-com/openapi/roledawn-com-signals-api-openapi.yml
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
  domain: roledawn.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 16:37:43 2027 GMT
  host: roledawn.com
  hsts: null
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
name: RoleDawn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RoleDawn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RoleDawn
provider_slug: roledawn-com
slug: roledawn-com-domain-security
source_filename: roledawn-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roledawn.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 16:37:43 2027 GMT\n  hsts: null\ndomains:\n- domain: roledawn.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roledawn-com/security/roledawn-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Hiring signals
- B2B Sales
---
