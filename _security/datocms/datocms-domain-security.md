---
api_specs:
- filename: datocms-environments-api-openapi.yml
  format: yaml
  label: DatoCMS Environments API
  slug: datocms-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datocms/openapi/datocms-environments-api-openapi.yml
- filename: datocms-fields-api-openapi.yml
  format: yaml
  label: DatoCMS Fields API
  slug: datocms-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datocms/openapi/datocms-fields-api-openapi.yml
- filename: datocms-item-types-api-openapi.yml
  format: yaml
  label: DatoCMS Item Types API
  slug: datocms-item-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datocms/openapi/datocms-item-types-api-openapi.yml
- filename: datocms-items-api-openapi.yml
  format: yaml
  label: DatoCMS Items API
  slug: datocms-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datocms/openapi/datocms-items-api-openapi.yml
- filename: datocms-site-api-openapi.yml
  format: yaml
  label: DatoCMS Site API
  slug: datocms-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datocms/openapi/datocms-site-api-openapi.yml
- filename: datocms-uploads-api-openapi.yml
  format: yaml
  label: DatoCMS Uploads API
  slug: datocms-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datocms/openapi/datocms-uploads-api-openapi.yml
- filename: datocms-webhooks-api-openapi.yml
  format: yaml
  label: DatoCMS Webhooks API
  slug: datocms-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datocms/openapi/datocms-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: datocms.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 12 08:47:09 2027 GMT
  host: www.datocms.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 21:16:19 2027 GMT
  host: graphql.datocms.com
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
- cert_expires: Feb 24 21:16:19 2027 GMT
  host: site-api.datocms.com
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
name: DatoCMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DatoCMS, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: DatoCMS
provider_slug: datocms
slug: datocms-domain-security
source_filename: datocms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.datocms.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 08:47:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: graphql.datocms.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 21:16:19 2027 GMT\n  hsts: null\n- host: site-api.datocms.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 21:16:19 2027 GMT\n  hsts: null\ndomains:\n- domain: datocms.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n \
  \ mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datocms/security/datocms-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- CMS
- Content Delivery
- Content Management
- GraphQL
- Headless CMS
---
