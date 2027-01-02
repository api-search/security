---
api_specs:
- filename: curbwaste-catalog-api-openapi.yml
  format: yaml
  label: Curbwaste Catalog API
  slug: curbwaste-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbwaste/openapi/curbwaste-catalog-api-openapi.yml
- filename: curbwaste-customers-api-openapi.yml
  format: yaml
  label: Curbwaste Customers API
  slug: curbwaste-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbwaste/openapi/curbwaste-customers-api-openapi.yml
- filename: curbwaste-locations-api-openapi.yml
  format: yaml
  label: Curbwaste Locations API
  slug: curbwaste-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbwaste/openapi/curbwaste-locations-api-openapi.yml
- filename: curbwaste-zones-api-openapi.yml
  format: yaml
  label: Curbwaste Zones API
  slug: curbwaste-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbwaste/openapi/curbwaste-zones-api-openapi.yml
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
  domain: curbwaste.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - google
  - openai
  - twilio
hosts:
- cert_expires: Feb 10 11:46:53 2027 GMT
  host: www.curbwaste.com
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
- cert_expires: Feb  7 18:04:22 2027 GMT
  host: docs.curbwaste.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: api.curbwaste.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Curbwaste Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Curbwaste, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Curbwaste
provider_slug: curbwaste
slug: curbwaste-domain-security
source_filename: curbwaste-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.curbwaste.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 11:46:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.curbwaste.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 18:04:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.curbwaste.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: curbwaste.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - google\n  - openai\n\
  \  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/curbwaste/security/curbwaste-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Waste
- Software
- Software-as-a-Service
- Logistics
- Haulers
---
