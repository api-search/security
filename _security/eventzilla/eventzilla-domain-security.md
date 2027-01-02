---
api_specs:
- filename: eventzilla-attendees-api-openapi.yml
  format: yaml
  label: Eventzilla Attendees API
  slug: eventzilla-attendees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventzilla/openapi/eventzilla-attendees-api-openapi.yml
- filename: eventzilla-categories-api-openapi.yml
  format: yaml
  label: Eventzilla Categories API
  slug: eventzilla-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventzilla/openapi/eventzilla-categories-api-openapi.yml
- filename: eventzilla-checkout-api-openapi.yml
  format: yaml
  label: Eventzilla Checkout API
  slug: eventzilla-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventzilla/openapi/eventzilla-checkout-api-openapi.yml
- filename: eventzilla-events-api-openapi.yml
  format: yaml
  label: Eventzilla Events API
  slug: eventzilla-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventzilla/openapi/eventzilla-events-api-openapi.yml
- filename: eventzilla-tickets-api-openapi.yml
  format: yaml
  label: Eventzilla Tickets API
  slug: eventzilla-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventzilla/openapi/eventzilla-tickets-api-openapi.yml
- filename: eventzilla-transactions-api-openapi.yml
  format: yaml
  label: Eventzilla Transactions API
  slug: eventzilla-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventzilla/openapi/eventzilla-transactions-api-openapi.yml
- filename: eventzilla-users-api-openapi.yml
  format: yaml
  label: Eventzilla Users API
  slug: eventzilla-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventzilla/openapi/eventzilla-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: eventzilla.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - hubspot
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: eventzillaapi.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: www.eventzilla.net
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: developer.eventzilla.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 23 23:59:59 2027 GMT
  host: www.eventzillaapi.net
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Eventzilla Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eventzilla, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Eventzilla
provider_slug: eventzilla
slug: eventzilla-domain-security
source_filename: eventzilla-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eventzilla.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: false\n- host: developer.eventzilla.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: false\n- host: www.eventzillaapi.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: eventzilla.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: eventzillaapi.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eventzilla/security/eventzilla-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Event
- Ticketing
- Registration
- Attendees
- Event Management
---
