---
api_specs:
- filename: sana-assignments-api-openapi.yml
  format: yaml
  label: Sana Assignments API
  slug: sana-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana/openapi/sana-assignments-api-openapi.yml
- filename: sana-authentication-api-openapi.yml
  format: yaml
  label: Sana Authentication API
  slug: sana-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana/openapi/sana-authentication-api-openapi.yml
- filename: sana-courses-api-openapi.yml
  format: yaml
  label: Sana Courses API
  slug: sana-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana/openapi/sana-courses-api-openapi.yml
- filename: sana-groups-api-openapi.yml
  format: yaml
  label: Sana Groups API
  slug: sana-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana/openapi/sana-groups-api-openapi.yml
- filename: sana-paths-api-openapi.yml
  format: yaml
  label: Sana Paths API
  slug: sana-paths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana/openapi/sana-paths-api-openapi.yml
- filename: sana-programs-api-openapi.yml
  format: yaml
  label: Sana Programs API
  slug: sana-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana/openapi/sana-programs-api-openapi.yml
- filename: sana-reporting-api-openapi.yml
  format: yaml
  label: Sana Reporting API
  slug: sana-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana/openapi/sana-reporting-api-openapi.yml
- filename: sana-teamspaces-api-openapi.yml
  format: yaml
  label: Sana Teamspaces API
  slug: sana-teamspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana/openapi/sana-teamspaces-api-openapi.yml
- filename: sana-users-api-openapi.yml
  format: yaml
  label: Sana Users API
  slug: sana-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana/openapi/sana-users-api-openapi.yml
- filename: sana-x-api-api-openapi.yml
  format: yaml
  label: Sana x API
  slug: sana-x-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sana/openapi/sana-x-api-api-openapi.yml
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
  domain: sanalabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - zoom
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
- cert_expires: Mar 15 01:43:46 2027 GMT
  host: www.sanalabs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 15:21:45 2027 GMT
  host: docs.sana.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 21:16:32 2027 GMT
  host: app.sana.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sana Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sana, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sana
provider_slug: sana
slug: sana-domain-security
source_filename: sana-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sanalabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 01:43:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sana.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:21:45 2027 GMT\n  hsts: false\n- host: app.sana.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 21:16:32 2027 GMT\n  hsts: null\ndomains:\n- domain: sanalabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: sana.ai\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sana/security/sana-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Enterprise AI
- Artificial Intelligence
- LMS
- Knowledge Management
- Agents
- SCIM
- xAPI
- REST API
---
