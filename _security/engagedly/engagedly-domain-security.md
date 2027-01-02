---
api_specs:
- filename: engagedly-activities-api-openapi.yml
  format: yaml
  label: Engagedly Activities API
  slug: engagedly-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagedly/openapi/engagedly-activities-api-openapi.yml
- filename: engagedly-businesses-api-openapi.yml
  format: yaml
  label: Engagedly Businesses API
  slug: engagedly-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagedly/openapi/engagedly-businesses-api-openapi.yml
- filename: engagedly-departments-api-openapi.yml
  format: yaml
  label: Engagedly Departments API
  slug: engagedly-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagedly/openapi/engagedly-departments-api-openapi.yml
- filename: engagedly-job-titles-api-openapi.yml
  format: yaml
  label: Engagedly Job Titles API
  slug: engagedly-job-titles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagedly/openapi/engagedly-job-titles-api-openapi.yml
- filename: engagedly-locations-api-openapi.yml
  format: yaml
  label: Engagedly Locations API
  slug: engagedly-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagedly/openapi/engagedly-locations-api-openapi.yml
- filename: engagedly-permissions-api-openapi.yml
  format: yaml
  label: Engagedly Permissions API
  slug: engagedly-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagedly/openapi/engagedly-permissions-api-openapi.yml
- filename: engagedly-user-attributes-api-openapi.yml
  format: yaml
  label: Engagedly User Attributes API
  slug: engagedly-user-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagedly/openapi/engagedly-user-attributes-api-openapi.yml
- filename: engagedly-users-api-openapi.yml
  format: yaml
  label: Engagedly Users API
  slug: engagedly-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagedly/openapi/engagedly-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: engagedly.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - hubspot
hosts:
- cert_expires: Feb 18 00:22:41 2027 GMT
  host: engagedly.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: api.engagedly.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Engagedly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Engagedly, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Engagedly
provider_slug: engagedly
slug: engagedly-domain-security
source_filename: engagedly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: engagedly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 00:22:41 2027 GMT\n  hsts: false\n- host: api.engagedly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: engagedly.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/engagedly/security/engagedly-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Performance Management
- HR Software
- Employee Engagement
- Goal Tracking
- 360 Feedback
- LMS
- Employee Recognition
- Talent Management
- OKRs
- People Operations
---
