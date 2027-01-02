---
api_specs:
- filename: live-nation-bookings-api-openapi.yml
  format: yaml
  label: Live Nation Bookings API
  slug: live-nation-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/live-nation/openapi/live-nation-bookings-api-openapi.yml
- filename: live-nation-events-api-openapi.yml
  format: yaml
  label: Live Nation Events API
  slug: live-nation-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/live-nation/openapi/live-nation-events-api-openapi.yml
- filename: live-nation-healhtcheck-api-openapi.yml
  format: yaml
  label: Live Nation Healhtcheck API
  slug: live-nation-healhtcheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/live-nation/openapi/live-nation-healhtcheck-api-openapi.yml
- filename: live-nation-manifests-api-openapi.yml
  format: yaml
  label: Live Nation Manifests API
  slug: live-nation-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/live-nation/openapi/live-nation-manifests-api-openapi.yml
- filename: live-nation-mfxapi-api-openapi.yml
  format: yaml
  label: Live Nation Mfxapi API
  slug: live-nation-mfxapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/live-nation/openapi/live-nation-mfxapi-api-openapi.yml
- filename: live-nation-orders-api-openapi.yml
  format: yaml
  label: Live Nation Orders API
  slug: live-nation-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/live-nation/openapi/live-nation-orders-api-openapi.yml
- filename: live-nation-tm-3pi-api-api-openapi.yml
  format: yaml
  label: Live Nation Tm 3Pi API
  slug: live-nation-tm-3pi-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/live-nation/openapi/live-nation-tm-3pi-api-api-openapi.yml
- filename: live-nation-health-check-api-openapi.yml
  format: yaml
  label: Live Nation Health Check API
  slug: live-nation-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/live-nation/openapi/live-nation-health-check-api-openapi.yml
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
  domain: livenation.com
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
  - globalsign
  - google
  - microsoft
  - notion
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ticketmaster.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - facebook
  - globalsign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: May  2 16:08:23 2027 GMT
  host: www.livenation.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: developer.ticketmaster.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 15 21:58:27 2027 GMT
  host: app.ticketmaster.eu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Live Nation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Live Nation, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Live Nation
provider_slug: live-nation
slug: live-nation-domain-security
source_filename: live-nation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.livenation.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  2 16:08:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: developer.ticketmaster.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: false\n- host: app.ticketmaster.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 21:58:27 2027 GMT\n  hsts: null\ndomains:\n- domain: livenation.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ticketmaster.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/live-nation/security/live-nation-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Entertainment
- Ticketing
- Live Events
- Music
- Technology
---
