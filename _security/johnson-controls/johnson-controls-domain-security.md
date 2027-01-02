---
api_specs:
- filename: johnson-controls-activities-api-openapi.yml
  format: yaml
  label: Johnson Controls Activities API
  slug: johnson-controls-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnson-controls/openapi/johnson-controls-activities-api-openapi.yml
- filename: johnson-controls-alarms-api-openapi.yml
  format: yaml
  label: Johnson Controls Alarms API
  slug: johnson-controls-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnson-controls/openapi/johnson-controls-alarms-api-openapi.yml
- filename: johnson-controls-audits-api-openapi.yml
  format: yaml
  label: Johnson Controls Audits API
  slug: johnson-controls-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnson-controls/openapi/johnson-controls-audits-api-openapi.yml
- filename: johnson-controls-authentication-api-openapi.yml
  format: yaml
  label: Johnson Controls Authentication API
  slug: johnson-controls-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnson-controls/openapi/johnson-controls-authentication-api-openapi.yml
- filename: johnson-controls-equipment-api-openapi.yml
  format: yaml
  label: Johnson Controls Equipment API
  slug: johnson-controls-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnson-controls/openapi/johnson-controls-equipment-api-openapi.yml
- filename: johnson-controls-network-devices-api-openapi.yml
  format: yaml
  label: Johnson Controls network devices API
  slug: johnson-controls-network-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnson-controls/openapi/johnson-controls-network-devices-api-openapi.yml
- filename: johnson-controls-objects-api-openapi.yml
  format: yaml
  label: Johnson Controls Objects API
  slug: johnson-controls-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnson-controls/openapi/johnson-controls-objects-api-openapi.yml
- filename: johnson-controls-schemas-api-openapi.yml
  format: yaml
  label: Johnson Controls Schemas API
  slug: johnson-controls-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnson-controls/openapi/johnson-controls-schemas-api-openapi.yml
- filename: johnson-controls-spaces-api-openapi.yml
  format: yaml
  label: Johnson Controls Spaces API
  slug: johnson-controls-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnson-controls/openapi/johnson-controls-spaces-api-openapi.yml
- filename: johnson-controls-streaming-api-openapi.yml
  format: yaml
  label: Johnson Controls Streaming API
  slug: johnson-controls-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnson-controls/openapi/johnson-controls-streaming-api-openapi.yml
- filename: johnson-controls-time-series-api-openapi.yml
  format: yaml
  label: Johnson Controls time series API
  slug: johnson-controls-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnson-controls/openapi/johnson-controls-time-series-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: johnsoncontrols.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 18 07:22:53 2027 GMT
  host: www.johnsoncontrols.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Johnson Controls Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Johnson Controls, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Johnson Controls
provider_slug: johnson-controls
slug: johnson-controls-domain-security
source_filename: johnson-controls-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.johnsoncontrols.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 07:22:53 2027 GMT\n  hsts: null\ndomains:\n- domain: johnsoncontrols.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - google\n  - hubspot\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/johnson-controls/security/johnson-controls-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Building Automation
- Energy Storage
- Fire & Security
- HVAC
- Smart Buildings
- Fortune 100
---
