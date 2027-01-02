---
api_specs:
- filename: apifuse-analytics-api-openapi.yml
  format: yaml
  label: Apifuse Analytics API
  slug: apifuse-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apifuse/openapi/apifuse-analytics-api-openapi.yml
- filename: apifuse-connectors-api-openapi.yml
  format: yaml
  label: Apifuse Connectors API
  slug: apifuse-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apifuse/openapi/apifuse-connectors-api-openapi.yml
- filename: apifuse-integrations-api-openapi.yml
  format: yaml
  label: Apifuse Integrations API
  slug: apifuse-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apifuse/openapi/apifuse-integrations-api-openapi.yml
- filename: apifuse-users-api-openapi.yml
  format: yaml
  label: Apifuse Users API
  slug: apifuse-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apifuse/openapi/apifuse-users-api-openapi.yml
- filename: apifuse-workflows-api-openapi.yml
  format: yaml
  label: Apifuse Workflows API
  slug: apifuse-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apifuse/openapi/apifuse-workflows-api-openapi.yml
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
  domain: apifuse.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
hosts:
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: apifuse.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: api.apifuse.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apifuse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apifuse, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Apifuse
provider_slug: apifuse
slug: apifuse-domain-security
source_filename: apifuse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apifuse.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: false\n- host: api.apifuse.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: apifuse.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apifuse/security/apifuse-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Embedded Integrations
- Integration Platform
- Integration
- iPaaS
- Marketplace
- Software-as-a-Service
- Workflow Automation
---
