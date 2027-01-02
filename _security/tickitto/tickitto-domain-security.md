---
api_specs:
- filename: tickitto-authentication-api-openapi.yml
  format: yaml
  label: Tickitto Authentication API
  slug: tickitto-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickitto/openapi/tickitto-authentication-api-openapi.yml
- filename: tickitto-availability-api-openapi.yml
  format: yaml
  label: Tickitto Availability API
  slug: tickitto-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickitto/openapi/tickitto-availability-api-openapi.yml
- filename: tickitto-basket-api-openapi.yml
  format: yaml
  label: Tickitto Basket API
  slug: tickitto-basket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickitto/openapi/tickitto-basket-api-openapi.yml
- filename: tickitto-events-api-openapi.yml
  format: yaml
  label: Tickitto Events API
  slug: tickitto-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickitto/openapi/tickitto-events-api-openapi.yml
- filename: tickitto-metadata-api-openapi.yml
  format: yaml
  label: Tickitto Metadata API
  slug: tickitto-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickitto/openapi/tickitto-metadata-api-openapi.yml
- filename: tickitto-search-api-openapi.yml
  format: yaml
  label: Tickitto Search API
  slug: tickitto-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickitto/openapi/tickitto-search-api-openapi.yml
- filename: tickitto-system-status-api-openapi.yml
  format: yaml
  label: Tickitto System Status API
  slug: tickitto-system-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickitto/openapi/tickitto-system-status-api-openapi.yml
- filename: tickitto-webhooks-api-openapi.yml
  format: yaml
  label: Tickitto Webhooks API
  slug: tickitto-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickitto/openapi/tickitto-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tickitto.com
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
  domain: tickitto.tech
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 21 06:20:08 2027 GMT
  host: tickitto.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:03:40 2027 GMT
  host: docs.tickitto.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 16:17:13 2027 GMT
  host: tickitto.tech
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tickitto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tickitto, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tickitto
provider_slug: tickitto
slug: tickitto-domain-security
source_filename: tickitto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tickitto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 06:20:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.tickitto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:03:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: tickitto.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 16:17:13 2027 GMT\n  hsts: null\ndomains:\n- domain: tickitto.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: tickitto.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tickitto/security/tickitto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Ticketing
- Event
- Marketplace
- Travel & Experiences
- Entertainment
- Payments
- Commerce
---
