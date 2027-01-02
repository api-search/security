---
api_specs:
- filename: ninetyio-issues-api-openapi.yml
  format: yaml
  label: Ninety.io Issues API
  slug: ninetyio-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninetyio/openapi/ninetyio-issues-api-openapi.yml
- filename: ninetyio-milestones-api-openapi.yml
  format: yaml
  label: Ninety.io Milestones API
  slug: ninetyio-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninetyio/openapi/ninetyio-milestones-api-openapi.yml
- filename: ninetyio-rocks-api-openapi.yml
  format: yaml
  label: Ninety.io Rocks API
  slug: ninetyio-rocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninetyio/openapi/ninetyio-rocks-api-openapi.yml
- filename: ninetyio-scorecard-api-openapi.yml
  format: yaml
  label: Ninety.io Scorecard API
  slug: ninetyio-scorecard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninetyio/openapi/ninetyio-scorecard-api-openapi.yml
- filename: ninetyio-teams-api-openapi.yml
  format: yaml
  label: Ninety.io Teams API
  slug: ninetyio-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninetyio/openapi/ninetyio-teams-api-openapi.yml
- filename: ninetyio-to-dos-api-openapi.yml
  format: yaml
  label: Ninety.io To-Dos API
  slug: ninetyio-to-dos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninetyio/openapi/ninetyio-to-dos-api-openapi.yml
- filename: ninetyio-users-api-openapi.yml
  format: yaml
  label: Ninety.io Users API
  slug: ninetyio-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninetyio/openapi/ninetyio-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ninety.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 21 18:55:06 2027 GMT
  host: www.ninety.io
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
- cert_expires: Jun  2 08:43:12 2027 GMT
  host: help.ninety.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: api.public.ninety.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ninety.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ninety.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ninety.io
provider_slug: ninetyio
slug: ninetyio-domain-security
source_filename: ninetyio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ninety.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 18:55:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.ninety.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 08:43:12 2027 GMT\n  hsts: false\n- host: api.public.ninety.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ninety.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ninetyio/security/ninetyio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- EOS
- Entrepreneurial Operating System
- Business Management
- Meetings
- Productivity
- Scorecards
- Team Management
- Goal Tracking
---
