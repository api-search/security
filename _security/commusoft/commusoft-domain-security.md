---
api_specs:
- filename: commusoft-authentication-api-openapi.yml
  format: yaml
  label: Commusoft Authentication API
  slug: commusoft-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commusoft/openapi/commusoft-authentication-api-openapi.yml
- filename: commusoft-contacts-api-openapi.yml
  format: yaml
  label: Commusoft Contacts API
  slug: commusoft-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commusoft/openapi/commusoft-contacts-api-openapi.yml
- filename: commusoft-customers-api-openapi.yml
  format: yaml
  label: Commusoft Customers API
  slug: commusoft-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commusoft/openapi/commusoft-customers-api-openapi.yml
- filename: commusoft-diary-events-api-openapi.yml
  format: yaml
  label: Commusoft Diary Events API
  slug: commusoft-diary-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commusoft/openapi/commusoft-diary-events-api-openapi.yml
- filename: commusoft-locations-api-openapi.yml
  format: yaml
  label: Commusoft Locations API
  slug: commusoft-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commusoft/openapi/commusoft-locations-api-openapi.yml
- filename: commusoft-suppliers-api-openapi.yml
  format: yaml
  label: Commusoft Suppliers API
  slug: commusoft-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commusoft/openapi/commusoft-suppliers-api-openapi.yml
- filename: commusoft-titles-api-openapi.yml
  format: yaml
  label: Commusoft Titles API
  slug: commusoft-titles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commusoft/openapi/commusoft-titles-api-openapi.yml
- filename: commusoft-users-api-openapi.yml
  format: yaml
  label: Commusoft Users API
  slug: commusoft-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commusoft/openapi/commusoft-users-api-openapi.yml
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
  domain: commusoft.com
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
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apiary.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 11:33:37 2027 GMT
  host: www.commusoft.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: commusoft.docs.apiary.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.commusoft.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Commusoft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Commusoft, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Commusoft
provider_slug: commusoft
slug: commusoft-domain-security
source_filename: commusoft-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.commusoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 11:33:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: commusoft.docs.apiary.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\n- host: api.commusoft.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: commusoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: apiary.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/commusoft/security/commusoft-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Field Service Management
- Job Management
- HVAC
- Plumbing
- Trade
- Scheduling
- Invoicing
- Engineers
- Customers
- Service History
---
