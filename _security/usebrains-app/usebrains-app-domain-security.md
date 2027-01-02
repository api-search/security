---
api_specs:
- filename: usebrains-app-auth-api-openapi.yml
  format: yaml
  label: Brains Auth API
  slug: usebrains-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-auth-api-openapi.yml
- filename: usebrains-app-discovery-api-openapi.yml
  format: yaml
  label: Brains Discovery API
  slug: usebrains-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-discovery-api-openapi.yml
- filename: usebrains-app-health-api-openapi.yml
  format: yaml
  label: Brains Health API
  slug: usebrains-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-health-api-openapi.yml
- filename: usebrains-app-session-api-openapi.yml
  format: yaml
  label: Brains Session API
  slug: usebrains-app-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-session-api-openapi.yml
- filename: usebrains-app-tools-api-openapi.yml
  format: yaml
  label: Brains Tools API
  slug: usebrains-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-tools-api-openapi.yml
- filename: usebrains-app-wiki-api-openapi.yml
  format: yaml
  label: Brains Wiki API
  slug: usebrains-app-wiki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-wiki-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: usebrains.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 20 14:14:45 2027 GMT
  host: usebrains.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 18:31:40 2027 GMT
  host: lets.usebrains.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Brains Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brains, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Brains
provider_slug: usebrains-app
slug: usebrains-app-domain-security
source_filename: usebrains-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usebrains.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 14:14:45 2027 GMT\n  hsts: false\n- host: lets.usebrains.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 18:31:40 2027 GMT\n  hsts: null\ndomains:\n- domain: usebrains.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usebrains-app/security/usebrains-app-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- AI Assistant
- Project Memory
- Data Export
---
