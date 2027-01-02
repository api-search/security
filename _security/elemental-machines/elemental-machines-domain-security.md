---
api_specs:
- filename: elemental-machines-alert-logs-api-openapi.yml
  format: yaml
  label: Elemental Machines Alert Logs API
  slug: elemental-machines-alert-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elemental-machines/openapi/elemental-machines-alert-logs-api-openapi.yml
- filename: elemental-machines-alert-rules-api-openapi.yml
  format: yaml
  label: Elemental Machines Alert Rules API
  slug: elemental-machines-alert-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elemental-machines/openapi/elemental-machines-alert-rules-api-openapi.yml
- filename: elemental-machines-authentication-api-openapi.yml
  format: yaml
  label: Elemental Machines Authentication API
  slug: elemental-machines-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elemental-machines/openapi/elemental-machines-authentication-api-openapi.yml
- filename: elemental-machines-groups-api-openapi.yml
  format: yaml
  label: Elemental Machines Groups API
  slug: elemental-machines-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elemental-machines/openapi/elemental-machines-groups-api-openapi.yml
- filename: elemental-machines-machines-api-openapi.yml
  format: yaml
  label: Elemental Machines API
  slug: elemental-machines-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elemental-machines/openapi/elemental-machines-machines-api-openapi.yml
- filename: elemental-machines-machines-sample-stats-api-openapi.yml
  format: yaml
  label: Elemental Machines Sample Stats API
  slug: elemental-machines-machines-sample-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elemental-machines/openapi/elemental-machines-machines-sample-stats-api-openapi.yml
- filename: elemental-machines-machines-samples-api-openapi.yml
  format: yaml
  label: Elemental Machines Samples API
  slug: elemental-machines-machines-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elemental-machines/openapi/elemental-machines-machines-samples-api-openapi.yml
- filename: elemental-machines-machines-usage-api-openapi.yml
  format: yaml
  label: Elemental Machines Usage API
  slug: elemental-machines-machines-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elemental-machines/openapi/elemental-machines-machines-usage-api-openapi.yml
- filename: elemental-machines-release-notes-api-openapi.yml
  format: yaml
  label: Elemental Machines Release Notes API
  slug: elemental-machines-release-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elemental-machines/openapi/elemental-machines-release-notes-api-openapi.yml
- filename: elemental-machines-status-api-openapi.yml
  format: yaml
  label: Elemental Machines Status API
  slug: elemental-machines-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elemental-machines/openapi/elemental-machines-status-api-openapi.yml
- filename: elemental-machines-user-activities-api-openapi.yml
  format: yaml
  label: Elemental Machines User Activities API
  slug: elemental-machines-user-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elemental-machines/openapi/elemental-machines-user-activities-api-openapi.yml
- filename: elemental-machines-users-api-openapi.yml
  format: yaml
  label: Elemental Machines Users API
  slug: elemental-machines-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elemental-machines/openapi/elemental-machines-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: elementalmachines.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: elementalmachines.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 11:26:30 2027 GMT
  host: elementalmachines.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 18:43:35 2027 GMT
  host: api.elementalmachines.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Elemental Machines Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elemental Machines, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Elemental Machines
provider_slug: elemental-machines
slug: elemental-machines-domain-security
source_filename: elemental-machines-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: elementalmachines.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:26:30 2027 GMT\n  hsts: false\n- host: api.elementalmachines.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 18:43:35 2027 GMT\n  hsts: false\ndomains:\n- domain: elementalmachines.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: elementalmachines.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elemental-machines/security/elemental-machines-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Lab Operations
- Laboratory Monitoring
- IoT
- Sensors
- Life Sciences
- Cold Chain
- Environmental Monitoring
- Equipment Utilization
- Asset Management
- Alerting
- Compliance
- GxP
- Manufacturing
- Time Series
---
