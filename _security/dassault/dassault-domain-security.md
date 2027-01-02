---
api_specs:
- filename: dassault-accreditations-api-openapi.yml
  format: yaml
  label: Dassault Systèmes Accreditations API
  slug: dassault-accreditations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dassault/openapi/dassault-accreditations-api-openapi.yml
- filename: dassault-leads-opportunities-api-openapi.yml
  format: yaml
  label: Dassault Systèmes Leads Opportunities API
  slug: dassault-leads-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dassault/openapi/dassault-leads-opportunities-api-openapi.yml
- filename: dassault-orders-api-openapi.yml
  format: yaml
  label: Dassault Systèmes Orders API
  slug: dassault-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dassault/openapi/dassault-orders-api-openapi.yml
- filename: dassault-portfolio-items-api-openapi.yml
  format: yaml
  label: Dassault Systèmes Portfolio Items API
  slug: dassault-portfolio-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dassault/openapi/dassault-portfolio-items-api-openapi.yml
- filename: dassault-price-lists-api-openapi.yml
  format: yaml
  label: Dassault Systèmes Price Lists API
  slug: dassault-price-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dassault/openapi/dassault-price-lists-api-openapi.yml
- filename: dassault-api-keys-api-openapi.yml
  format: yaml
  label: Dassault Systèmes API Keys API
  slug: dassault-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dassault/openapi/dassault-api-keys-api-openapi.yml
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
  domain: 3ds.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - cisco
  - docusign
  - facebook
  - globalsign
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Jan 15 18:25:38 2027 GMT
  host: www.3ds.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 08:01:38 2027 GMT
  host: apigw-prd.3ds.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 19:55:38 2027 GMT
  host: partners.3ds.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dassault Systèmes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dassault Systèmes, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dassault Systèmes
provider_slug: dassault
slug: dassault-domain-security
source_filename: dassault-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.3ds.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 18:25:38 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: apigw-prd.3ds.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 08:01:38 2027 GMT\n  hsts: null\n- host: partners.3ds.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 19:55:38 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: 3ds.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dassault/security/dassault-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- 3DEXPERIENCE
- PLM
- CAD
- Manufacturing
- Solid Works
- CATIA
- ENOVIA
- Engineering
- 3D Collaboration
- Database
- Distributed SQL
- Cloud
- ACID
---
