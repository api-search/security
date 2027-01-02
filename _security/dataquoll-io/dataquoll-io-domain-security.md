---
api_specs:
- filename: dataquoll-io-addresses-api-openapi.yml
  format: yaml
  label: DataQuoll Addresses API
  slug: dataquoll-io-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquoll-io/openapi/dataquoll-io-addresses-api-openapi.yml
- filename: dataquoll-io-calendars-api-openapi.yml
  format: yaml
  label: DataQuoll Calendars API
  slug: dataquoll-io-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquoll-io/openapi/dataquoll-io-calendars-api-openapi.yml
- filename: dataquoll-io-declarations-api-openapi.yml
  format: yaml
  label: DataQuoll Declarations API
  slug: dataquoll-io-declarations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquoll-io/openapi/dataquoll-io-declarations-api-openapi.yml
- filename: dataquoll-io-events-api-openapi.yml
  format: yaml
  label: DataQuoll Events API
  slug: dataquoll-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquoll-io/openapi/dataquoll-io-events-api-openapi.yml
- filename: dataquoll-io-facilities-api-openapi.yml
  format: yaml
  label: DataQuoll Facilities API
  slug: dataquoll-io-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquoll-io/openapi/dataquoll-io-facilities-api-openapi.yml
- filename: dataquoll-io-gauges-api-openapi.yml
  format: yaml
  label: DataQuoll Gauges API
  slug: dataquoll-io-gauges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquoll-io/openapi/dataquoll-io-gauges-api-openapi.yml
- filename: dataquoll-io-hazard-history-api-openapi.yml
  format: yaml
  label: DataQuoll Hazard history API
  slug: dataquoll-io-hazard-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquoll-io/openapi/dataquoll-io-hazard-history-api-openapi.yml
- filename: dataquoll-io-incidents-api-openapi.yml
  format: yaml
  label: DataQuoll Incidents API
  slug: dataquoll-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquoll-io/openapi/dataquoll-io-incidents-api-openapi.yml
- filename: dataquoll-io-meta-api-openapi.yml
  format: yaml
  label: DataQuoll Meta API
  slug: dataquoll-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquoll-io/openapi/dataquoll-io-meta-api-openapi.yml
- filename: dataquoll-io-mobile-sites-api-openapi.yml
  format: yaml
  label: DataQuoll Mobile sites API
  slug: dataquoll-io-mobile-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquoll-io/openapi/dataquoll-io-mobile-sites-api-openapi.yml
- filename: dataquoll-io-publications-api-openapi.yml
  format: yaml
  label: DataQuoll Publications API
  slug: dataquoll-io-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquoll-io/openapi/dataquoll-io-publications-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dataquoll.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: emergencyapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 17:46:31 2027 GMT
  host: dataquoll.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 00:35:54 2027 GMT
  host: emergencyapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DataQuoll Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataQuoll, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: DataQuoll
provider_slug: dataquoll-io
slug: dataquoll-io-domain-security
source_filename: dataquoll-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dataquoll.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:46:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: emergencyapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 00:35:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dataquoll.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: emergencyapi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dataquoll-io/security/dataquoll-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Data
- Emergency
- Australia
- Public Data
---
