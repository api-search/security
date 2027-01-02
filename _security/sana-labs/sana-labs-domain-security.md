---
api_specs:
- filename: sana-labs-assignments-api-openapi.yml
  format: yaml
  label: Sana Assignments API
  slug: sana-labs-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana-labs/openapi/sana-labs-assignments-api-openapi.yml
- filename: sana-labs-authentication-api-openapi.yml
  format: yaml
  label: Sana Authentication API
  slug: sana-labs-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana-labs/openapi/sana-labs-authentication-api-openapi.yml
- filename: sana-labs-courses-api-openapi.yml
  format: yaml
  label: Sana Courses API
  slug: sana-labs-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana-labs/openapi/sana-labs-courses-api-openapi.yml
- filename: sana-labs-groups-api-openapi.yml
  format: yaml
  label: Sana Groups API
  slug: sana-labs-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana-labs/openapi/sana-labs-groups-api-openapi.yml
- filename: sana-labs-insights-api-openapi.yml
  format: yaml
  label: Sana Insights API
  slug: sana-labs-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana-labs/openapi/sana-labs-insights-api-openapi.yml
- filename: sana-labs-paths-api-openapi.yml
  format: yaml
  label: Sana Paths API
  slug: sana-labs-paths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana-labs/openapi/sana-labs-paths-api-openapi.yml
- filename: sana-labs-programs-api-openapi.yml
  format: yaml
  label: Sana Programs API
  slug: sana-labs-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana-labs/openapi/sana-labs-programs-api-openapi.yml
- filename: sana-labs-reporting-api-openapi.yml
  format: yaml
  label: Sana Reporting API
  slug: sana-labs-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana-labs/openapi/sana-labs-reporting-api-openapi.yml
- filename: sana-labs-teamspaces-api-openapi.yml
  format: yaml
  label: Sana Teamspaces API
  slug: sana-labs-teamspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana-labs/openapi/sana-labs-teamspaces-api-openapi.yml
- filename: sana-labs-users-api-openapi.yml
  format: yaml
  label: Sana Users API
  slug: sana-labs-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana-labs/openapi/sana-labs-users-api-openapi.yml
- filename: sana-labs-x-api-api-openapi.yml
  format: yaml
  label: Sana x API
  slug: sana-labs-x-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana-labs/openapi/sana-labs-x-api-api-openapi.yml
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
  domain: sana.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - stripe
  - zoom
hosts:
- cert_expires: Feb 13 19:14:32 2027 GMT
  host: www.sana.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 15:21:45 2027 GMT
  host: docs.sana.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: <domain>.sana.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sana Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sana, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sana
provider_slug: sana-labs
slug: sana-labs-domain-security
source_filename: sana-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sana.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 19:14:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sana.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:21:45 2027 GMT\n  hsts: false\n- host: <domain>.sana.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sana.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sana-labs/security/sana-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Knowledge
- Learning
- LMS
- Agents
- Knowledge Management
---
