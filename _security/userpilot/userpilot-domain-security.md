---
api_specs:
- filename: userpilot-analytics-api-openapi.yml
  format: yaml
  label: Userpilot Analytics API
  slug: userpilot-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/userpilot/openapi/userpilot-analytics-api-openapi.yml
- filename: userpilot-background-jobs-api-openapi.yml
  format: yaml
  label: Userpilot Background Jobs API
  slug: userpilot-background-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/userpilot/openapi/userpilot-background-jobs-api-openapi.yml
- filename: userpilot-companies-api-openapi.yml
  format: yaml
  label: Userpilot Companies API
  slug: userpilot-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/userpilot/openapi/userpilot-companies-api-openapi.yml
- filename: userpilot-imports-api-openapi.yml
  format: yaml
  label: Userpilot Imports API
  slug: userpilot-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/userpilot/openapi/userpilot-imports-api-openapi.yml
- filename: userpilot-track-api-openapi.yml
  format: yaml
  label: Userpilot Track API
  slug: userpilot-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/userpilot/openapi/userpilot-track-api-openapi.yml
- filename: userpilot-realtime-api-openapi.yml
  format: yaml
  label: Userpilot Realtime API
  slug: userpilot-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/userpilot/openapi/userpilot-realtime-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: userpilot.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: userpilot.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 15:17:04 2027 GMT
  host: userpilot.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 06:47:46 2027 GMT
  host: docs.userpilot.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 22 09:43:47 2027 GMT
  host: analytex.userpilot.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Userpilot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Userpilot, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Userpilot
provider_slug: userpilot
slug: userpilot-domain-security
source_filename: userpilot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: userpilot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:17:04 2027 GMT\n  hsts: false\n- host: docs.userpilot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 06:47:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: analytex.userpilot.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 09:43:47 2027 GMT\n  hsts: null\ndomains:\n- domain: userpilot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: userpilot.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/userpilot/security/userpilot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Product
- Onboarding
- In-App Guidance
- Analytics
- Customer Success
---
