---
api_specs:
- filename: lifebyspot-enrollments-api-openapi.yml
  format: yaml
  label: Enrollments
  slug: enrollments
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-enrollments-api-openapi.yml
- filename: lifebyspot-events-api-openapi.yml
  format: yaml
  label: Events
  slug: events
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-events-api-openapi.yml
- filename: lifebyspot-bearer-token-api-openapi.yml
  format: yaml
  label: Spot Insurance Bearer Token API
  slug: lifebyspot-bearer-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-bearer-token-api-openapi.yml
- filename: lifebyspot-quote-v1-api-openapi.yml
  format: yaml
  label: Spot Insurance Quote v1 API
  slug: lifebyspot-quote-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-quote-v1-api-openapi.yml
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
  domain: getspot.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - postman
  - stripe
hosts:
- cert_expires: May  5 23:59:59 2027 GMT
  host: www.getspot.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 01:10:36 2027 GMT
  host: docs.getspot.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun  1 00:15:07 2027 GMT
  host: api.sandbox.getspot.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spot Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spot Insurance, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Spot Insurance
provider_slug: lifebyspot
slug: lifebyspot-domain-security
source_filename: lifebyspot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getspot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: false\n- host: docs.getspot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 01:10:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sandbox.getspot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 00:15:07 2027 GMT\n  hsts: null\ndomains:\n- domain: getspot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lifebyspot/security/lifebyspot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Insurance
- Embedded
- Finance
---
