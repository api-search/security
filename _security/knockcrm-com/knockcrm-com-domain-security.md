---
api_specs:
- filename: knockcrm-com-appointment-api-openapi.yml
  format: yaml
  label: Knock Appointment API
  slug: knockcrm-com-appointment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-appointment-api-openapi.yml
- filename: knockcrm-com-community-api-openapi.yml
  format: yaml
  label: Knock Community API
  slug: knockcrm-com-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-community-api-openapi.yml
- filename: knockcrm-com-prospect-api-openapi.yml
  format: yaml
  label: Knock Prospect API
  slug: knockcrm-com-prospect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-prospect-api-openapi.yml
- filename: knockcrm-com-users-api-openapi.yml
  format: yaml
  label: Knock Users API
  slug: knockcrm-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-users-api-openapi.yml
- filename: knockcrm-com-visit-api-openapi.yml
  format: yaml
  label: Knock Visit API
  slug: knockcrm-com-visit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-visit-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: knockcrm.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - twilio
hosts:
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: www.knockcrm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Knock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Knock, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Knock
provider_slug: knockcrm-com
slug: knockcrm-com-domain-security
source_filename: knockcrm-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.knockcrm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: knockcrm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/knockcrm-com/security/knockcrm-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- CRM
- Property Management
- Multifamily
- Real Estate
- Leasing
- PropTech
- RealPage
---
