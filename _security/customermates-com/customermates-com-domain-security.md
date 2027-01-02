---
api_specs:
- filename: customermates-com-addresses-api-openapi.yml
  format: yaml
  label: Customermates Addresses API
  slug: customermates-com-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-addresses-api-openapi.yml
- filename: customermates-com-data-views-api-openapi.yml
  format: yaml
  label: Customermates Data Views API
  slug: customermates-com-data-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-data-views-api-openapi.yml
- filename: customermates-com-files-api-openapi.yml
  format: yaml
  label: Customermates Files API
  slug: customermates-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-files-api-openapi.yml
- filename: customermates-com-knowledge-base-api-openapi.yml
  format: yaml
  label: Customermates Knowledge Base API
  slug: customermates-com-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-knowledge-base-api-openapi.yml
- filename: customermates-com-members-api-openapi.yml
  format: yaml
  label: Customermates Members API
  slug: customermates-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-members-api-openapi.yml
- filename: customermates-com-messaging-api-openapi.yml
  format: yaml
  label: Customermates Messaging API
  slug: customermates-com-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-messaging-api-openapi.yml
- filename: customermates-com-operations-api-openapi.yml
  format: yaml
  label: Customermates Operations API
  slug: customermates-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-operations-api-openapi.yml
- filename: customermates-com-record-links-api-openapi.yml
  format: yaml
  label: Customermates Record Links API
  slug: customermates-com-record-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-record-links-api-openapi.yml
- filename: customermates-com-records-api-openapi.yml
  format: yaml
  label: Customermates Records API
  slug: customermates-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-records-api-openapi.yml
- filename: customermates-com-roles-api-openapi.yml
  format: yaml
  label: Customermates Roles API
  slug: customermates-com-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-roles-api-openapi.yml
- filename: customermates-com-routines-api-openapi.yml
  format: yaml
  label: Customermates Routines API
  slug: customermates-com-routines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-routines-api-openapi.yml
- filename: customermates-com-trash-api-openapi.yml
  format: yaml
  label: Customermates Trash API
  slug: customermates-com-trash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-trash-api-openapi.yml
- filename: customermates-com-users-api-openapi.yml
  format: yaml
  label: Customermates Users API
  slug: customermates-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-users-api-openapi.yml
- filename: customermates-com-webhooks-api-openapi.yml
  format: yaml
  label: Customermates Webhooks API
  slug: customermates-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-webhooks-api-openapi.yml
- filename: customermates-com-widgets-api-openapi.yml
  format: yaml
  label: Customermates Widgets API
  slug: customermates-com-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-widgets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: customermates.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 20:12:34 2027 GMT
  host: customermates.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Customermates Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Customermates, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Customermates
provider_slug: customermates-com
slug: customermates-com-domain-security
source_filename: customermates-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: customermates.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 20:12:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: customermates.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/customermates-com/security/customermates-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- CRM
- Open Source
- Artificial Intelligence
- Software-as-a-Service
---
