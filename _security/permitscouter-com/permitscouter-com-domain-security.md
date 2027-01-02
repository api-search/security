---
api_specs:
- filename: permitscouter-com-contractors-api-openapi.yml
  format: yaml
  label: Permit Scouter Contractors API
  slug: permitscouter-com-contractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permitscouter-com/openapi/permitscouter-com-contractors-api-openapi.yml
- filename: permitscouter-com-coverage-api-openapi.yml
  format: yaml
  label: Permit Scouter Coverage API
  slug: permitscouter-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permitscouter-com/openapi/permitscouter-com-coverage-api-openapi.yml
- filename: permitscouter-com-health-api-openapi.yml
  format: yaml
  label: Permit Scouter Health API
  slug: permitscouter-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permitscouter-com/openapi/permitscouter-com-health-api-openapi.yml
- filename: permitscouter-com-permit-scouter-api-openapi.yml
  format: yaml
  label: Permit Scouter Permit Scouter API
  slug: permitscouter-com-permit-scouter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permitscouter-com/openapi/permitscouter-com-permit-scouter-api-openapi.yml
- filename: permitscouter-com-permits-api-openapi.yml
  format: yaml
  label: Permit Scouter Permits API
  slug: permitscouter-com-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permitscouter-com/openapi/permitscouter-com-permits-api-openapi.yml
- filename: permitscouter-com-properties-api-openapi.yml
  format: yaml
  label: Permit Scouter Properties API
  slug: permitscouter-com-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permitscouter-com/openapi/permitscouter-com-properties-api-openapi.yml
- filename: permitscouter-com-sample-api-openapi.yml
  format: yaml
  label: Permit Scouter Sample API
  slug: permitscouter-com-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permitscouter-com/openapi/permitscouter-com-sample-api-openapi.yml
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
  domain: permitscouter.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 10 18:42:25 2027 GMT
  host: permitscouter.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 18:42:25 2027 GMT
  host: api.permitscouter.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Permit Scouter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Permit Scouter, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Permit Scouter
provider_slug: permitscouter-com
slug: permitscouter-com-domain-security
source_filename: permitscouter-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: permitscouter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 18:42:25 2027 GMT\n  hsts: false\n- host: api.permitscouter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 18:42:25 2027 GMT\n  hsts: null\ndomains:\n- domain: permitscouter.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/permitscouter-com/security/permitscouter-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Real-Time Data
- Building Permits
- USDC Payments
---
