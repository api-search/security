---
api_specs:
- filename: tanium-actions-api-openapi.yml
  format: yaml
  label: Tanium Actions API
  slug: tanium-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-actions-api-openapi.yml
- filename: tanium-alerts-api-openapi.yml
  format: yaml
  label: Tanium Alerts API
  slug: tanium-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-alerts-api-openapi.yml
- filename: tanium-authentication-api-openapi.yml
  format: yaml
  label: Tanium Authentication API
  slug: tanium-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-authentication-api-openapi.yml
- filename: tanium-connections-api-openapi.yml
  format: yaml
  label: Tanium Connections API
  slug: tanium-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-connections-api-openapi.yml
- filename: tanium-destinations-api-openapi.yml
  format: yaml
  label: Tanium Destinations API
  slug: tanium-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-destinations-api-openapi.yml
- filename: tanium-events-api-openapi.yml
  format: yaml
  label: Tanium Events API
  slug: tanium-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-events-api-openapi.yml
- filename: tanium-evidence-api-openapi.yml
  format: yaml
  label: Tanium Evidence API
  slug: tanium-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-evidence-api-openapi.yml
- filename: tanium-file-downloads-api-openapi.yml
  format: yaml
  label: Tanium File Downloads API
  slug: tanium-file-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-file-downloads-api-openapi.yml
- filename: tanium-file-operations-api-openapi.yml
  format: yaml
  label: Tanium File Operations API
  slug: tanium-file-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-file-operations-api-openapi.yml
- filename: tanium-groups-api-openapi.yml
  format: yaml
  label: Tanium Groups API
  slug: tanium-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-groups-api-openapi.yml
- filename: tanium-intel-documents-api-openapi.yml
  format: yaml
  label: Tanium Intel Documents API
  slug: tanium-intel-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-intel-documents-api-openapi.yml
- filename: tanium-labels-api-openapi.yml
  format: yaml
  label: Tanium Labels API
  slug: tanium-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-labels-api-openapi.yml
- filename: tanium-packages-api-openapi.yml
  format: yaml
  label: Tanium Packages API
  slug: tanium-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-packages-api-openapi.yml
- filename: tanium-processes-api-openapi.yml
  format: yaml
  label: Tanium Processes API
  slug: tanium-processes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-processes-api-openapi.yml
- filename: tanium-questions-api-openapi.yml
  format: yaml
  label: Tanium Questions API
  slug: tanium-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-questions-api-openapi.yml
- filename: tanium-saved-questions-api-openapi.yml
  format: yaml
  label: Tanium Saved Questions API
  slug: tanium-saved-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-saved-questions-api-openapi.yml
- filename: tanium-schedules-api-openapi.yml
  format: yaml
  label: Tanium Schedules API
  slug: tanium-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-schedules-api-openapi.yml
- filename: tanium-sensors-api-openapi.yml
  format: yaml
  label: Tanium Sensors API
  slug: tanium-sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-sensors-api-openapi.yml
- filename: tanium-snapshots-api-openapi.yml
  format: yaml
  label: Tanium Snapshots API
  slug: tanium-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-snapshots-api-openapi.yml
- filename: tanium-sources-api-openapi.yml
  format: yaml
  label: Tanium Sources API
  slug: tanium-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-sources-api-openapi.yml
- filename: tanium-status-api-openapi.yml
  format: yaml
  label: Tanium Status API
  slug: tanium-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanium/openapi/tanium-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tanium.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 22 03:20:44 2027 GMT
  host: developer.tanium.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:05:34 2027 GMT
  host: www.tanium.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 01:07:24 2027 GMT
  host: docs.tanium.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tanium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tanium, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Tanium
provider_slug: tanium
slug: tanium-domain-security
source_filename: tanium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.tanium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 03:20:44 2027 GMT\n  hsts: false\n- host: www.tanium.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:05:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.tanium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:07:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tanium.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tanium/security/tanium-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Compliance
- Endpoint Management
- Patch Management
- Security
- Threat Detection
- Unified Endpoint Management
- Endpoint Security
---
