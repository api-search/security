---
api_specs:
- filename: medblocks-certificates-api-openapi.yml
  format: yaml
  label: Medblocks Certificates API
  slug: medblocks-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-certificates-api-openapi.yml
- filename: medblocks-connections-api-openapi.yml
  format: yaml
  label: Medblocks Connections API
  slug: medblocks-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-connections-api-openapi.yml
- filename: medblocks-events-api-openapi.yml
  format: yaml
  label: Medblocks Events API
  slug: medblocks-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-events-api-openapi.yml
- filename: medblocks-feeds-api-openapi.yml
  format: yaml
  label: Medblocks Feeds API
  slug: medblocks-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-feeds-api-openapi.yml
- filename: medblocks-health-api-openapi.yml
  format: yaml
  label: Medblocks Health API
  slug: medblocks-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-health-api-openapi.yml
- filename: medblocks-launch-contexts-api-openapi.yml
  format: yaml
  label: Medblocks Launch Contexts API
  slug: medblocks-launch-contexts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-launch-contexts-api-openapi.yml
- filename: medblocks-patient-sessions-api-openapi.yml
  format: yaml
  label: Medblocks Patient Sessions API
  slug: medblocks-patient-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-patient-sessions-api-openapi.yml
- filename: medblocks-patients-api-openapi.yml
  format: yaml
  label: Medblocks Patients API
  slug: medblocks-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-patients-api-openapi.yml
- filename: medblocks-webhooks-api-openapi.yml
  format: yaml
  label: Medblocks Webhooks API
  slug: medblocks-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-webhooks-api-openapi.yml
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
  domain: medblocks.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  9 12:29:28 2027 GMT
  host: medblocks.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 16 17:22:39 2027 GMT
  host: app.medblocks.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Medblocks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Medblocks, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Medblocks
provider_slug: medblocks
slug: medblocks-domain-security
source_filename: medblocks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: medblocks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:29:28 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: app.medblocks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 17:22:39 2027 GMT\n  hsts: false\ndomains:\n- domain: medblocks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/medblocks/security/medblocks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health
- Healthcare
- FHIR
- openEHR
- Interoperability
- Electronic Health Records
- Patient Access
- Health Data
- SMART on FHIR
- Webhook
- MCP
- Company
---
