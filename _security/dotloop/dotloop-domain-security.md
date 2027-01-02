---
api_specs:
- filename: dotloop-account-api-openapi.yml
  format: yaml
  label: dotloop Account API
  slug: dotloop-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotloop/openapi/dotloop-account-api-openapi.yml
- filename: dotloop-activities-api-openapi.yml
  format: yaml
  label: dotloop Activities API
  slug: dotloop-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotloop/openapi/dotloop-activities-api-openapi.yml
- filename: dotloop-contacts-api-openapi.yml
  format: yaml
  label: dotloop Contacts API
  slug: dotloop-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotloop/openapi/dotloop-contacts-api-openapi.yml
- filename: dotloop-documents-api-openapi.yml
  format: yaml
  label: dotloop Documents API
  slug: dotloop-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotloop/openapi/dotloop-documents-api-openapi.yml
- filename: dotloop-folders-api-openapi.yml
  format: yaml
  label: dotloop Folders API
  slug: dotloop-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotloop/openapi/dotloop-folders-api-openapi.yml
- filename: dotloop-loop-details-api-openapi.yml
  format: yaml
  label: dotloop Loop Details API
  slug: dotloop-loop-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotloop/openapi/dotloop-loop-details-api-openapi.yml
- filename: dotloop-loop-it-api-openapi.yml
  format: yaml
  label: dotloop Loop It API
  slug: dotloop-loop-it-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotloop/openapi/dotloop-loop-it-api-openapi.yml
- filename: dotloop-loop-templates-api-openapi.yml
  format: yaml
  label: dotloop Loop Templates API
  slug: dotloop-loop-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotloop/openapi/dotloop-loop-templates-api-openapi.yml
- filename: dotloop-loops-api-openapi.yml
  format: yaml
  label: dotloop Loops API
  slug: dotloop-loops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotloop/openapi/dotloop-loops-api-openapi.yml
- filename: dotloop-participants-api-openapi.yml
  format: yaml
  label: dotloop Participants API
  slug: dotloop-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotloop/openapi/dotloop-participants-api-openapi.yml
- filename: dotloop-profiles-api-openapi.yml
  format: yaml
  label: dotloop Profiles API
  slug: dotloop-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotloop/openapi/dotloop-profiles-api-openapi.yml
- filename: dotloop-tasks-api-openapi.yml
  format: yaml
  label: dotloop Tasks API
  slug: dotloop-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotloop/openapi/dotloop-tasks-api-openapi.yml
- filename: dotloop-webhooks-api-openapi.yml
  format: yaml
  label: dotloop Webhooks API
  slug: dotloop-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotloop/openapi/dotloop-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dotloop.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - docusign
  - facebook
  - google
  - slack
hosts:
- cert_expires: May  3 23:59:59 2027 GMT
  host: www.dotloop.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  3 23:59:59 2027 GMT
  host: api-gateway.dotloop.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: dotloop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for dotloop, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: dotloop
provider_slug: dotloop
slug: dotloop-domain-security
source_filename: dotloop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dotloop.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-gateway.dotloop.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: dotloop.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - docusign\n  - facebook\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/dotloop/security/dotloop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Transaction Management
- Loops
- Documents
- E-Signature
- Zillow Group
---
