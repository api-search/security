---
api_specs:
- filename: united-airlines-booking-api-openapi.yml
  format: yaml
  label: United Airlines Booking API
  slug: united-airlines-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-airlines/openapi/united-airlines-booking-api-openapi.yml
- filename: united-airlines-servicing-api-openapi.yml
  format: yaml
  label: United Airlines Servicing API
  slug: united-airlines-servicing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-airlines/openapi/united-airlines-servicing-api-openapi.yml
- filename: united-airlines-shopping-api-openapi.yml
  format: yaml
  label: United Airlines Shopping API
  slug: united-airlines-shopping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-airlines/openapi/united-airlines-shopping-api-openapi.yml
- filename: united-airlines-status-api-openapi.yml
  format: yaml
  label: United Airlines Status API
  slug: united-airlines-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-airlines/openapi/united-airlines-status-api-openapi.yml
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
  domain: united.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
  - twilio
  - webex
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: iata.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - globalsign
  - miro
  - openai
hosts:
- cert_expires: May 29 23:59:59 2027 GMT
  host: www.united.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.developer.iata.org
  https: false
  https_record:
    present: false
- host: api.united.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: United Airlines Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for United Airlines, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: United Airlines
provider_slug: united-airlines
slug: united-airlines-domain-security
source_filename: united-airlines-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.united.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: null\n- host: api.developer.iata.org\n  https_record:\n    present: false\n  https: false\n- host: api.united.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: united.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - twilio\n  - webex\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: iata.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - globalsign\n  - miro\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/united-airlines/security/united-airlines-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Airlines
- Travel
- Flight Booking
- NDC
- Loyalty
- Fortune 100
- Aviation
---
