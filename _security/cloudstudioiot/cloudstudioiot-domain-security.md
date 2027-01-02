---
api_specs:
- filename: cloudstudioiot-access-tokens-api-openapi.yml
  format: yaml
  label: Cloud Studio IoT Access tokens API
  slug: cloudstudioiot-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudstudioiot/openapi/cloudstudioiot-access-tokens-api-openapi.yml
- filename: cloudstudioiot-alarms-api-openapi.yml
  format: yaml
  label: Cloud Studio IoT Alarms API
  slug: cloudstudioiot-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudstudioiot/openapi/cloudstudioiot-alarms-api-openapi.yml
- filename: cloudstudioiot-alerts-api-openapi.yml
  format: yaml
  label: Cloud Studio IoT Alerts API
  slug: cloudstudioiot-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudstudioiot/openapi/cloudstudioiot-alerts-api-openapi.yml
- filename: cloudstudioiot-endpoint-data-api-openapi.yml
  format: yaml
  label: Cloud Studio IoT Endpoint data API
  slug: cloudstudioiot-endpoint-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudstudioiot/openapi/cloudstudioiot-endpoint-data-api-openapi.yml
- filename: cloudstudioiot-geozones-api-openapi.yml
  format: yaml
  label: Cloud Studio IoT Geozones API
  slug: cloudstudioiot-geozones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudstudioiot/openapi/cloudstudioiot-geozones-api-openapi.yml
- filename: cloudstudioiot-instance-api-openapi.yml
  format: yaml
  label: Cloud Studio IoT Instance API
  slug: cloudstudioiot-instance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudstudioiot/openapi/cloudstudioiot-instance-api-openapi.yml
- filename: cloudstudioiot-webhooks-api-openapi.yml
  format: yaml
  label: Cloud Studio IoT Webhooks API
  slug: cloudstudioiot-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudstudioiot/openapi/cloudstudioiot-webhooks-api-openapi.yml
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
  domain: cloudstudioiot.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cloud.studio
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 07:43:05 2027 GMT
  host: cloudstudioiot.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: gear.cloud.studio
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cloud Studio IoT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloud Studio IoT, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cloud Studio IoT
provider_slug: cloudstudioiot
slug: cloudstudioiot-domain-security
source_filename: cloudstudioiot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cloudstudioiot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 07:43:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gear.cloud.studio\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: cloudstudioiot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cloud.studio\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudstudioiot/security/cloudstudioiot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- IoT
- Artificial Intelligence
- Industrial
- Platform
---
