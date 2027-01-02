---
api_specs:
- filename: getyourguide-bookings-api-openapi.yml
  format: yaml
  label: GetYourGuide Bookings API
  slug: getyourguide-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourguide/openapi/getyourguide-bookings-api-openapi.yml
- filename: getyourguide-carts-api-openapi.yml
  format: yaml
  label: GetYourGuide Carts API
  slug: getyourguide-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourguide/openapi/getyourguide-carts-api-openapi.yml
- filename: getyourguide-categories-api-openapi.yml
  format: yaml
  label: GetYourGuide Categories API
  slug: getyourguide-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourguide/openapi/getyourguide-categories-api-openapi.yml
- filename: getyourguide-configuration-api-openapi.yml
  format: yaml
  label: GetYourGuide Configuration API
  slug: getyourguide-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourguide/openapi/getyourguide-configuration-api-openapi.yml
- filename: getyourguide-options-api-openapi.yml
  format: yaml
  label: GetYourGuide Options API
  slug: getyourguide-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourguide/openapi/getyourguide-options-api-openapi.yml
- filename: getyourguide-reviews-api-openapi.yml
  format: yaml
  label: GetYourGuide Reviews API
  slug: getyourguide-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourguide/openapi/getyourguide-reviews-api-openapi.yml
- filename: getyourguide-suppliers-api-openapi.yml
  format: yaml
  label: GetYourGuide Suppliers API
  slug: getyourguide-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourguide/openapi/getyourguide-suppliers-api-openapi.yml
- filename: getyourguide-tours-api-openapi.yml
  format: yaml
  label: GetYourGuide Tours API
  slug: getyourguide-tours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourguide/openapi/getyourguide-tours-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "pki.goog"
  - 0 iodef "mailto:caa-iodef@getyourguide.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getyourguide.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - globalsign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  4 07:44:02 2027 GMT
  host: getyourguide.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 14:47:49 2027 GMT
  host: code.getyourguide.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 07:23:38 2027 GMT
  host: api.getyourguide.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GetYourGuide Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GetYourGuide, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GetYourGuide
provider_slug: getyourguide
slug: getyourguide-domain-security
source_filename: getyourguide-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getyourguide.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 07:44:02 2027 GMT\n  hsts: null\n- host: code.getyourguide.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 14:47:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.getyourguide.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 07:23:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getyourguide.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 iodef \"mailto:caa-iodef@getyourguide.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getyourguide/security/getyourguide-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Travel
- Tourism
- Tours and Activities
- Marketplace
- Booking
- Experience
- Affiliates
- Partner API
- E-Commerce
---
