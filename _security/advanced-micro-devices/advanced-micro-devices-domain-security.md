---
api_specs:
- filename: advanced-micro-devices-configuration-api-openapi.yml
  format: yaml
  label: Advanced Micro Devices Configuration API
  slug: advanced-micro-devices-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advanced-micro-devices/openapi/advanced-micro-devices-configuration-api-openapi.yml
- filename: advanced-micro-devices-credits-api-openapi.yml
  format: yaml
  label: Advanced Micro Devices Credits API
  slug: advanced-micro-devices-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advanced-micro-devices/openapi/advanced-micro-devices-credits-api-openapi.yml
- filename: advanced-micro-devices-devices-api-openapi.yml
  format: yaml
  label: Advanced Micro Devices API
  slug: advanced-micro-devices-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advanced-micro-devices/openapi/advanced-micro-devices-devices-api-openapi.yml
- filename: advanced-micro-devices-health-api-openapi.yml
  format: yaml
  label: Advanced Micro Devices Health API
  slug: advanced-micro-devices-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advanced-micro-devices/openapi/advanced-micro-devices-health-api-openapi.yml
- filename: advanced-micro-devices-instances-api-openapi.yml
  format: yaml
  label: Advanced Micro Devices Instances API
  slug: advanced-micro-devices-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advanced-micro-devices/openapi/advanced-micro-devices-instances-api-openapi.yml
- filename: advanced-micro-devices-models-api-openapi.yml
  format: yaml
  label: Advanced Micro Devices Models API
  slug: advanced-micro-devices-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advanced-micro-devices/openapi/advanced-micro-devices-models-api-openapi.yml
- filename: advanced-micro-devices-monitoring-api-openapi.yml
  format: yaml
  label: Advanced Micro Devices Monitoring API
  slug: advanced-micro-devices-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advanced-micro-devices/openapi/advanced-micro-devices-monitoring-api-openapi.yml
- filename: advanced-micro-devices-performance-api-openapi.yml
  format: yaml
  label: Advanced Micro Devices Performance API
  slug: advanced-micro-devices-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advanced-micro-devices/openapi/advanced-micro-devices-performance-api-openapi.yml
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
  domain: amd.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - dropbox
  - google
  - notion
  - openai
  - slack
hosts:
- cert_expires: May 12 23:59:59 2027 GMT
  host: www.amd.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: developer.amd.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: rocm-mgmt.amd.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Advanced Micro Devices Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Advanced Micro Devices, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Advanced Micro Devices
provider_slug: advanced-micro-devices
slug: advanced-micro-devices-domain-security
source_filename: advanced-micro-devices-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.amd.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.amd.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: rocm-mgmt.amd.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amd.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - dropbox\n  - google\n  - notion\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/advanced-micro-devices/security/advanced-micro-devices-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Cloud Computing
- GPU
- HPC
- Machine Learning
- Semiconductors
- Fortune 500
---
