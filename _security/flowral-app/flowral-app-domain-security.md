---
api_specs:
- filename: flowral-app-auth-api-openapi.yml
  format: yaml
  label: Flowral Auth API
  slug: flowral-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowral-app/openapi/flowral-app-auth-api-openapi.yml
- filename: flowral-app-brainstorms-api-openapi.yml
  format: yaml
  label: Flowral Brainstorms API
  slug: flowral-app-brainstorms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowral-app/openapi/flowral-app-brainstorms-api-openapi.yml
- filename: flowral-app-flows-api-openapi.yml
  format: yaml
  label: Flowral Flows API
  slug: flowral-app-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowral-app/openapi/flowral-app-flows-api-openapi.yml
- filename: flowral-app-notifications-api-openapi.yml
  format: yaml
  label: Flowral Notifications API
  slug: flowral-app-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowral-app/openapi/flowral-app-notifications-api-openapi.yml
- filename: flowral-app-search-api-openapi.yml
  format: yaml
  label: Flowral Search API
  slug: flowral-app-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowral-app/openapi/flowral-app-search-api-openapi.yml
- filename: flowral-app-tasks-api-openapi.yml
  format: yaml
  label: Flowral Tasks API
  slug: flowral-app-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowral-app/openapi/flowral-app-tasks-api-openapi.yml
- filename: flowral-app-team-api-openapi.yml
  format: yaml
  label: Flowral Team API
  slug: flowral-app-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowral-app/openapi/flowral-app-team-api-openapi.yml
- filename: flowral-app-templates-api-openapi.yml
  format: yaml
  label: Flowral Templates API
  slug: flowral-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowral-app/openapi/flowral-app-templates-api-openapi.yml
- filename: flowral-app-work-api-openapi.yml
  format: yaml
  label: Flowral Work API
  slug: flowral-app-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowral-app/openapi/flowral-app-work-api-openapi.yml
- filename: flowral-app-workspace-api-openapi.yml
  format: yaml
  label: Flowral Workspace API
  slug: flowral-app-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowral-app/openapi/flowral-app-workspace-api-openapi.yml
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
  domain: flowral.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: flowral.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: api.flowral.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Flowral Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flowral, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Flowral
provider_slug: flowral-app
slug: flowral-app-domain-security
source_filename: flowral-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flowral.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: false\n- host: api.flowral.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: flowral.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flowral-app/security/flowral-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Project Management
- Software-as-a-Service
- Collaboration
- Agencies
- Team
---
