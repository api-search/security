---
api_specs:
- filename: tenfold-analytics-api-openapi.yml
  format: yaml
  label: Tenfold Analytics API
  slug: tenfold-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenfold/openapi/tenfold-analytics-api-openapi.yml
- filename: tenfold-authentication-api-openapi.yml
  format: yaml
  label: Tenfold Authentication API
  slug: tenfold-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenfold/openapi/tenfold-authentication-api-openapi.yml
- filename: tenfold-calls-api-openapi.yml
  format: yaml
  label: Tenfold Calls API
  slug: tenfold-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenfold/openapi/tenfold-calls-api-openapi.yml
- filename: tenfold-contact-lists-api-openapi.yml
  format: yaml
  label: Tenfold Contact Lists API
  slug: tenfold-contact-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenfold/openapi/tenfold-contact-lists-api-openapi.yml
- filename: tenfold-crm-records-api-openapi.yml
  format: yaml
  label: Tenfold CRM Records API
  slug: tenfold-crm-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenfold/openapi/tenfold-crm-records-api-openapi.yml
- filename: tenfold-organizations-api-openapi.yml
  format: yaml
  label: Tenfold Organizations API
  slug: tenfold-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenfold/openapi/tenfold-organizations-api-openapi.yml
- filename: tenfold-tracking-api-openapi.yml
  format: yaml
  label: Tenfold Tracking API
  slug: tenfold-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenfold/openapi/tenfold-tracking-api-openapi.yml
- filename: tenfold-users-api-openapi.yml
  format: yaml
  label: Tenfold Users API
  slug: tenfold-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenfold/openapi/tenfold-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tenfold.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
hosts:
- cert_expires: Jun  2 23:39:38 2027 GMT
  host: tenfold.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 08:32:00 2027 GMT
  host: apidocs.tenfold.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  2 23:39:38 2027 GMT
  host: api.tenfold.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tenfold Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tenfold, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tenfold
provider_slug: tenfold
slug: tenfold-domain-security
source_filename: tenfold-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tenfold.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 23:39:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.tenfold.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 08:32:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.tenfold.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 23:39:38 2027 GMT\n  hsts: null\ndomains:\n- domain: tenfold.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tenfold/security/tenfold-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- CTI
- Contact Center
- Telephony
- CRM Integration
- Call Analytics
- Customer Experience
- Voice
---
