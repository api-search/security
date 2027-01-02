---
api_specs:
- filename: pulse-software-authentication-api-openapi.yml
  format: yaml
  label: Pulse Software Authentication API
  slug: pulse-software-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-software/openapi/pulse-software-authentication-api-openapi.yml
- filename: pulse-software-corporate-planning-api-api-openapi.yml
  format: yaml
  label: Pulse Software Corporate Planning API
  slug: pulse-software-corporate-planning-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-software/openapi/pulse-software-corporate-planning-api-api-openapi.yml
- filename: pulse-software-forms-api-api-openapi.yml
  format: yaml
  label: Pulse Software Forms API
  slug: pulse-software-forms-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-software/openapi/pulse-software-forms-api-api-openapi.yml
- filename: pulse-software-learning-api-api-openapi.yml
  format: yaml
  label: Pulse Software Learning API
  slug: pulse-software-learning-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-software/openapi/pulse-software-learning-api-api-openapi.yml
- filename: pulse-software-project-api-api-openapi.yml
  format: yaml
  label: Pulse Software Project API
  slug: pulse-software-project-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-software/openapi/pulse-software-project-api-api-openapi.yml
- filename: pulse-software-recruitment-api-api-openapi.yml
  format: yaml
  label: Pulse Software Recruitment API
  slug: pulse-software-recruitment-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-software/openapi/pulse-software-recruitment-api-api-openapi.yml
- filename: pulse-software-sync-api-api-openapi.yml
  format: yaml
  label: Pulse Software Sync API
  slug: pulse-software-sync-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-software/openapi/pulse-software-sync-api-api-openapi.yml
- filename: pulse-software-user-details-api-api-openapi.yml
  format: yaml
  label: Pulse Software User Details API
  slug: pulse-software-user-details-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-software/openapi/pulse-software-user-details-api-api-openapi.yml
- filename: pulse-software-user-details-api-v2-api-openapi.yml
  format: yaml
  label: Pulse Software User Details API v2 API
  slug: pulse-software-user-details-api-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-software/openapi/pulse-software-user-details-api-v2-api-openapi.yml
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
  domain: pulsesoftware.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 26 06:32:18 2027 GMT
  host: pulsesoftware.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 06:32:18 2027 GMT
  host: apidoc.pulsesoftware.com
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
- host: '*.pulsesoftware.com'
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pulse Software Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pulse Software, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pulse Software
provider_slug: pulse-software
slug: pulse-software-domain-security
source_filename: pulse-software-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pulsesoftware.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:32:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidoc.pulsesoftware.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:32:18 2027 GMT\n  hsts: false\n- host: '*.pulsesoftware.com'\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: pulsesoftware.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pulse-software/security/pulse-software-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Pulse
- Automation
- Developers
---
