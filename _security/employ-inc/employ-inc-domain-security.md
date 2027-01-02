---
api_specs:
- filename: employ-inc-status-api-openapi.yml
  format: yaml
  label: Employ Inc Status API
  slug: employ-inc-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/employ-inc/openapi/employ-inc-status-api-openapi.yml
- filename: employ-inc-components-api-openapi.yml
  format: yaml
  label: Employ Components API
  slug: employ-inc-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/employ-inc/openapi/employ-inc-components-api-openapi.yml
- filename: employ-inc-incidents-api-openapi.yml
  format: yaml
  label: Employ Incidents API
  slug: employ-inc-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/employ-inc/openapi/employ-inc-incidents-api-openapi.yml
- filename: employ-inc-maintenance-api-openapi.yml
  format: yaml
  label: Employ Maintenance API
  slug: employ-inc-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/employ-inc/openapi/employ-inc-maintenance-api-openapi.yml
- filename: employ-inc-summary-api-openapi.yml
  format: yaml
  label: Employ Summary API
  slug: employ-inc-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/employ-inc/openapi/employ-inc-summary-api-openapi.yml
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
  domain: employinc.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Mar  3 19:24:21 2027 GMT
  host: www.employinc.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 13:22:21 2027 GMT
  host: status.employinc.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Employ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Employ, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Employ
provider_slug: employ-inc
slug: employ-inc-domain-security
source_filename: employ-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.employinc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 19:24:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: status.employinc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 13:22:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: employinc.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/employ-inc/security/employ-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- Recruiting
- Talent Acquisition
- Applicant Tracking
- Hiring
- Content
- Event
- Status
---
