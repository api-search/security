---
api_specs:
- filename: ironclad-authorization-api-openapi.yml
  format: yaml
  label: Ironclad Authorization API
  slug: ironclad-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad/openapi/ironclad-authorization-api-openapi.yml
- filename: ironclad-entities-api-openapi.yml
  format: yaml
  label: Ironclad Entities API
  slug: ironclad-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad/openapi/ironclad-entities-api-openapi.yml
- filename: ironclad-exports-api-openapi.yml
  format: yaml
  label: Ironclad Exports API
  slug: ironclad-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad/openapi/ironclad-exports-api-openapi.yml
- filename: ironclad-groups-api-openapi.yml
  format: yaml
  label: Ironclad Groups API
  slug: ironclad-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad/openapi/ironclad-groups-api-openapi.yml
- filename: ironclad-obligations-api-openapi.yml
  format: yaml
  label: Ironclad Obligations API
  slug: ironclad-obligations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad/openapi/ironclad-obligations-api-openapi.yml
- filename: ironclad-records-api-openapi.yml
  format: yaml
  label: Ironclad Records API
  slug: ironclad-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad/openapi/ironclad-records-api-openapi.yml
- filename: ironclad-resources-api-openapi.yml
  format: yaml
  label: Ironclad Resources API
  slug: ironclad-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad/openapi/ironclad-resources-api-openapi.yml
- filename: ironclad-schemas-api-openapi.yml
  format: yaml
  label: Ironclad Schemas API
  slug: ironclad-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad/openapi/ironclad-schemas-api-openapi.yml
- filename: ironclad-search-api-openapi.yml
  format: yaml
  label: Ironclad Search API
  slug: ironclad-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad/openapi/ironclad-search-api-openapi.yml
- filename: ironclad-users-api-openapi.yml
  format: yaml
  label: Ironclad Users API
  slug: ironclad-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad/openapi/ironclad-users-api-openapi.yml
- filename: ironclad-webhooks-api-openapi.yml
  format: yaml
  label: Ironclad Webhooks API
  slug: ironclad-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad/openapi/ironclad-webhooks-api-openapi.yml
- filename: ironclad-workflows-api-openapi.yml
  format: yaml
  label: Ironclad Workflows API
  slug: ironclad-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad/openapi/ironclad-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 iodef "mailto:security@ironcladhq.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ironcladapp.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - dropbox
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Jan 30 19:45:54 2027 GMT
  host: www.ironcladapp.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 07:14:52 2027 GMT
  host: developer.ironcladapp.com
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
- cert_expires: Feb  7 19:48:14 2027 GMT
  host: clickwrap-developer.ironcladapp.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ironclad Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ironclad, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ironclad
provider_slug: ironclad
slug: ironclad-domain-security
source_filename: ironclad-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ironcladapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 19:45:54 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: developer.ironcladapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 07:14:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: clickwrap-developer.ironcladapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 19:48:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ironcladapp.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:security@ironcladhq.com\"\
  \n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  - microsoft\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ironclad/security/ironclad-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Contract Lifecycle Management
- Contracts
- Legal Tech
- Legal Ops
- Enterprise
- Workflows
- E-Signature
- Clickwrap
- Artificial Intelligence
- OAuth
- SCIM
- Webhook
- Contract Management
- Authentication
---
