---
api_specs:
- filename: apiary-api-list-api-openapi.yml
  format: yaml
  label: Apiary API List API
  slug: apiary-api-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiary/openapi/apiary-api-list-api-openapi.yml
- filename: apiary-authentication-api-openapi.yml
  format: yaml
  label: Apiary Authentication API
  slug: apiary-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiary/openapi/apiary-authentication-api-openapi.yml
- filename: apiary-blueprint-api-openapi.yml
  format: yaml
  label: Apiary Blueprint API
  slug: apiary-blueprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiary/openapi/apiary-blueprint-api-openapi.yml
- filename: apiary-user-information-api-openapi.yml
  format: yaml
  label: Apiary User Information API
  slug: apiary-user-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiary/openapi/apiary-user-information-api-openapi.yml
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
  domain: apiary.io
  mta_sts: false
  mx: 2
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
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apiblueprint.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: apiary.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 18:27:19 2027 GMT
  host: apiblueprint.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: api.apiary.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Apiary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apiary, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Apiary
provider_slug: apiary
slug: apiary-domain-security
source_filename: apiary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apiary.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\n- host: apiblueprint.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:27:19 2027 GMT\n  hsts: false\n- host: api.apiary.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: apiary.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: apiblueprint.org\n  dnssec: false\n  dnssec_validated: false\n\
  \  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apiary/security/apiary-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- API Blueprint
- API Design
- API Testing
- Collaboration
- Design-First
- Documentation
- Mock Servers
- Oracle
---
