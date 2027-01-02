---
api_specs:
- filename: getlulu-dev-c-api-openapi.yml
  format: yaml
  label: getlulu-dev C API
  slug: getlulu-dev-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-c-api-openapi.yml
- filename: getlulu-dev-campaigns-api-openapi.yml
  format: yaml
  label: getlulu-dev Campaigns API
  slug: getlulu-dev-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-campaigns-api-openapi.yml
- filename: getlulu-dev-cron-api-openapi.yml
  format: yaml
  label: getlulu-dev Cron API
  slug: getlulu-dev-cron-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-cron-api-openapi.yml
- filename: getlulu-dev-health-api-openapi.yml
  format: yaml
  label: getlulu-dev Health API
  slug: getlulu-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-health-api-openapi.yml
- filename: getlulu-dev-i-api-openapi.yml
  format: yaml
  label: getlulu-dev I API
  slug: getlulu-dev-i-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-i-api-openapi.yml
- filename: getlulu-dev-install-md-api-openapi.yml
  format: yaml
  label: getlulu-dev Install.md API
  slug: getlulu-dev-install-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-install-md-api-openapi.yml
- filename: getlulu-dev-postback-api-openapi.yml
  format: yaml
  label: getlulu-dev Postback API
  slug: getlulu-dev-postback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-postback-api-openapi.yml
- filename: getlulu-dev-publishers-api-openapi.yml
  format: yaml
  label: getlulu-dev Publishers API
  slug: getlulu-dev-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-publishers-api-openapi.yml
- filename: getlulu-dev-readme-sponsor-api-openapi.yml
  format: yaml
  label: getlulu-dev Readme Sponsor API
  slug: getlulu-dev-readme-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-readme-sponsor-api-openapi.yml
- filename: getlulu-dev-reports-api-openapi.yml
  format: yaml
  label: getlulu-dev Reports API
  slug: getlulu-dev-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-reports-api-openapi.yml
- filename: getlulu-dev-rewards-api-openapi.yml
  format: yaml
  label: getlulu-dev Rewards API
  slug: getlulu-dev-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-rewards-api-openapi.yml
- filename: getlulu-dev-slot-api-openapi.yml
  format: yaml
  label: getlulu-dev Slot API
  slug: getlulu-dev-slot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-slot-api-openapi.yml
- filename: getlulu-dev-telemetry-api-openapi.yml
  format: yaml
  label: getlulu-dev Telemetry API
  slug: getlulu-dev-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-telemetry-api-openapi.yml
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
  domain: getlulu.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 20:05:08 2027 GMT
  host: getlulu.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 18:23:28 2027 GMT
  host: ads.getlulu.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: getlulu-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for getlulu-dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: getlulu-dev
provider_slug: getlulu-dev
slug: getlulu-dev-domain-security
source_filename: getlulu-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getlulu.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:05:08 2027 GMT\n  hsts: null\n- host: ads.getlulu.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 18:23:28 2027 GMT\n  hsts: null\ndomains:\n- domain: getlulu.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getlulu-dev/security/getlulu-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Advertising
- Monetization
- Artificial Intelligence
- MCP
- Software-as-a-Service
---
