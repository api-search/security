---
api_specs:
- filename: openpanel-event-api-openapi.yml
  format: yaml
  label: OpenPanel Event API
  slug: openpanel-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpanel/openapi/openpanel-event-api-openapi.yml
- filename: openpanel-export-api-openapi.yml
  format: yaml
  label: OpenPanel Export API
  slug: openpanel-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpanel/openapi/openpanel-export-api-openapi.yml
- filename: openpanel-import-api-openapi.yml
  format: yaml
  label: OpenPanel Import API
  slug: openpanel-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpanel/openapi/openpanel-import-api-openapi.yml
- filename: openpanel-insights-api-openapi.yml
  format: yaml
  label: OpenPanel Insights API
  slug: openpanel-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpanel/openapi/openpanel-insights-api-openapi.yml
- filename: openpanel-manage-api-openapi.yml
  format: yaml
  label: OpenPanel Manage API
  slug: openpanel-manage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpanel/openapi/openpanel-manage-api-openapi.yml
- filename: openpanel-profile-api-openapi.yml
  format: yaml
  label: OpenPanel Profile API
  slug: openpanel-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpanel/openapi/openpanel-profile-api-openapi.yml
- filename: openpanel-track-api-openapi.yml
  format: yaml
  label: OpenPanel Track API
  slug: openpanel-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpanel/openapi/openpanel-track-api-openapi.yml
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
  domain: openpanel.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 14:34:15 2027 GMT
  host: openpanel.dev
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
- cert_expires: Jan 18 19:54:09 2027 GMT
  host: api.openpanel.dev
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenPanel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenPanel, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OpenPanel
provider_slug: openpanel
slug: openpanel-domain-security
source_filename: openpanel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openpanel.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 14:34:15 2027 GMT\n  hsts: false\n- host: api.openpanel.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 19:54:09 2027 GMT\n  hsts: false\ndomains:\n- domain: openpanel.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openpanel/security/openpanel-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Event Tracking
- Funnels
- Open Source
- Product Analytics
- Real-Time Analytics
- User Analytics
---
