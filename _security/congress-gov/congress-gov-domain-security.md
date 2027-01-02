---
api_specs:
- filename: congress-gov-committee-meeting-api-openapi.yml
  format: yaml
  label: Congress.gov API Committee Meeting API
  slug: congress-gov-committee-meeting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-committee-meeting-api-openapi.yml
- filename: congress-gov-committee-print-api-openapi.yml
  format: yaml
  label: Congress.gov API Committee Print API
  slug: congress-gov-committee-print-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-committee-print-api-openapi.yml
- filename: congress-gov-committee-report-api-openapi.yml
  format: yaml
  label: Congress.gov API Committee Report API
  slug: congress-gov-committee-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-committee-report-api-openapi.yml
- filename: congress-gov-congress-api-openapi.yml
  format: yaml
  label: Congress.gov API Congress API
  slug: congress-gov-congress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-congress-api-openapi.yml
- filename: congress-gov-congressional-record-api-openapi.yml
  format: yaml
  label: Congress.gov API Congressional Record API
  slug: congress-gov-congressional-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-congressional-record-api-openapi.yml
- filename: congress-gov-crsreport-api-openapi.yml
  format: yaml
  label: Congress.gov API Crsreport API
  slug: congress-gov-crsreport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-crsreport-api-openapi.yml
- filename: congress-gov-daily-congressional-record-api-openapi.yml
  format: yaml
  label: Congress.gov API Daily Congressional Record API
  slug: congress-gov-daily-congressional-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-daily-congressional-record-api-openapi.yml
- filename: congress-gov-hearing-api-openapi.yml
  format: yaml
  label: Congress.gov API Hearing API
  slug: congress-gov-hearing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-hearing-api-openapi.yml
- filename: congress-gov-house-communication-api-openapi.yml
  format: yaml
  label: Congress.gov API House Communication API
  slug: congress-gov-house-communication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-house-communication-api-openapi.yml
- filename: congress-gov-house-requirement-api-openapi.yml
  format: yaml
  label: Congress.gov API House Requirement API
  slug: congress-gov-house-requirement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-house-requirement-api-openapi.yml
- filename: congress-gov-house-vote-api-openapi.yml
  format: yaml
  label: Congress.gov API House Vote API
  slug: congress-gov-house-vote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-house-vote-api-openapi.yml
- filename: congress-gov-member-api-openapi.yml
  format: yaml
  label: Congress.gov API Member API
  slug: congress-gov-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-member-api-openapi.yml
- filename: congress-gov-nomination-api-openapi.yml
  format: yaml
  label: Congress.gov API Nomination API
  slug: congress-gov-nomination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-nomination-api-openapi.yml
- filename: congress-gov-senate-communication-api-openapi.yml
  format: yaml
  label: Congress.gov API Senate Communication API
  slug: congress-gov-senate-communication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-senate-communication-api-openapi.yml
- filename: congress-gov-summaries-api-openapi.yml
  format: yaml
  label: Congress.gov API Summaries API
  slug: congress-gov-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-summaries-api-openapi.yml
- filename: congress-gov-treaty-api-openapi.yml
  format: yaml
  label: Congress.gov API Treaty API
  slug: congress-gov-treaty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-treaty-api-openapi.yml
- filename: congress-gov-amendments-api-openapi.yml
  format: yaml
  label: Congress.gov API Amendments API
  slug: congress-gov-amendments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-amendments-api-openapi.yml
- filename: congress-gov-bill-api-openapi.yml
  format: yaml
  label: Congress.gov API Bill API
  slug: congress-gov-bill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-bill-api-openapi.yml
- filename: congress-gov-bound-congressional-record-api-openapi.yml
  format: yaml
  label: Congress.gov API Bound Congressional Record API
  slug: congress-gov-bound-congressional-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-bound-congressional-record-api-openapi.yml
- filename: congress-gov-committee-api-openapi.yml
  format: yaml
  label: Congress.gov API Committee API
  slug: congress-gov-committee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/congress-gov/openapi/congress-gov-committee-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: congress.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 00:42:10 2027 GMT
  host: www.congress.gov
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 11:21:20 2027 GMT
  host: api.congress.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Library of Congress Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Library of Congress, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Library of Congress
provider_slug: congress-gov
slug: congress-gov-domain-security
source_filename: congress-gov-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.congress.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 00:42:10 2027 GMT\n  hsts: null\n- host: api.congress.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:21:20 2027 GMT\n  hsts: null\ndomains:\n- domain: congress.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/congress-gov/security/congress-gov-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Government
- Legislative
- Congress
- Bills
- Amendments
- Members
- Treaties
- Nominations
- Congressional Record
- US Federal
- Government Data
---
