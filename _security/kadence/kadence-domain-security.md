---
api_specs:
- filename: kadence-bookable-day-api-openapi.yml
  format: yaml
  label: Kadence Bookable Day API
  slug: kadence-bookable-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadence/openapi/kadence-bookable-day-api-openapi.yml
- filename: kadence-bookable-onsite-pass-api-openapi.yml
  format: yaml
  label: Kadence Bookable Onsite Pass API
  slug: kadence-bookable-onsite-pass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadence/openapi/kadence-bookable-onsite-pass-api-openapi.yml
- filename: kadence-bookable-space-api-openapi.yml
  format: yaml
  label: Kadence Bookable Space API
  slug: kadence-bookable-space-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadence/openapi/kadence-bookable-space-api-openapi.yml
- filename: kadence-booking-api-openapi.yml
  format: yaml
  label: Kadence Booking API
  slug: kadence-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadence/openapi/kadence-booking-api-openapi.yml
- filename: kadence-building-api-openapi.yml
  format: yaml
  label: Kadence Building API
  slug: kadence-building-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadence/openapi/kadence-building-api-openapi.yml
- filename: kadence-floor-api-openapi.yml
  format: yaml
  label: Kadence Floor API
  slug: kadence-floor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadence/openapi/kadence-floor-api-openapi.yml
- filename: kadence-neighborhood-api-openapi.yml
  format: yaml
  label: Kadence Neighborhood API
  slug: kadence-neighborhood-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadence/openapi/kadence-neighborhood-api-openapi.yml
- filename: kadence-space-api-openapi.yml
  format: yaml
  label: Kadence Space API
  slug: kadence-space-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadence/openapi/kadence-space-api-openapi.yml
- filename: kadence-user-api-openapi.yml
  format: yaml
  label: Kadence User API
  slug: kadence-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadence/openapi/kadence-user-api-openapi.yml
- filename: kadence-visit-api-openapi.yml
  format: yaml
  label: Kadence Visit API
  slug: kadence-visit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadence/openapi/kadence-visit-api-openapi.yml
- filename: kadence-visitor-api-openapi.yml
  format: yaml
  label: Kadence Visitor API
  slug: kadence-visitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadence/openapi/kadence-visitor-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "certainly.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kadence.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - postman
- bimi: true
  caa:
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: onkadence.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  1 23:59:59 2027 GMT
  host: kadence.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: api.onkadence.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: api.us.onkadence.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kadence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kadence, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Kadence
provider_slug: kadence
slug: kadence-domain-security
source_filename: kadence-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kadence.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.onkadence.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\n- host: api.us.onkadence.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: kadence.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"certainly.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: onkadence.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kadence/security/kadence-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Workplace
- Hybrid Work
- Desk Booking
- Room Booking
- Space Management
- Visitor Management
- Workplace Analytics
- Facilities
- OAuth
- Authentication
---
