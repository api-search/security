---
api_specs:
- filename: wattson-health-actions-api-openapi.yml
  format: yaml
  label: Wattson Health Actions API
  slug: wattson-health-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-actions-api-openapi.yml
- filename: wattson-health-automations-api-openapi.yml
  format: yaml
  label: Wattson Health Automations API
  slug: wattson-health-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-automations-api-openapi.yml
- filename: wattson-health-capabilities-api-openapi.yml
  format: yaml
  label: Wattson Health Capabilities API
  slug: wattson-health-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-capabilities-api-openapi.yml
- filename: wattson-health-communication-records-api-openapi.yml
  format: yaml
  label: Wattson Health Communication Records API
  slug: wattson-health-communication-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-communication-records-api-openapi.yml
- filename: wattson-health-configured-capabilities-api-openapi.yml
  format: yaml
  label: Wattson Health Configured Capabilities API
  slug: wattson-health-configured-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-configured-capabilities-api-openapi.yml
- filename: wattson-health-connections-api-openapi.yml
  format: yaml
  label: Wattson Health Connections API
  slug: wattson-health-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-connections-api-openapi.yml
- filename: wattson-health-organization-api-openapi.yml
  format: yaml
  label: Wattson Health Organization API
  slug: wattson-health-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-organization-api-openapi.yml
- filename: wattson-health-pipedream-api-openapi.yml
  format: yaml
  label: Wattson Health Pipedream API
  slug: wattson-health-pipedream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-pipedream-api-openapi.yml
- filename: wattson-health-recipes-api-openapi.yml
  format: yaml
  label: Wattson Health Recipes API
  slug: wattson-health-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-recipes-api-openapi.yml
- filename: wattson-health-run-groups-api-openapi.yml
  format: yaml
  label: Wattson Health Run Groups API
  slug: wattson-health-run-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-run-groups-api-openapi.yml
- filename: wattson-health-runs-api-openapi.yml
  format: yaml
  label: Wattson Health Runs API
  slug: wattson-health-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-runs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wattsonhealth.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Mar 14 05:26:28 2027 GMT
  host: www.wattsonhealth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wattson Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wattson Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wattson Health
provider_slug: wattson-health
slug: wattson-health-domain-security
source_filename: wattson-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wattsonhealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 05:26:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: wattsonhealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wattson-health/security/wattson-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Patient Engagement
- Pharmacy
- Automation
- AI Voice
- SMS
- Y Combinator
---
