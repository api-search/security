---
api_specs:
- filename: olo-webhooks-asyncapi.yml
  format: yaml
  label: Olo Webhooks
  slug: olo-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/olo/asyncapi/olo-webhooks-asyncapi.yml
- filename: olo-accounts-api-openapi.yml
  format: yaml
  label: Olo Accounts API
  slug: olo-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-accounts-api-openapi.yml
- filename: olo-accruals-api-openapi.yml
  format: yaml
  label: Olo Accruals API
  slug: olo-accruals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-accruals-api-openapi.yml
- filename: olo-brand-api-openapi.yml
  format: yaml
  label: Olo Brand API
  slug: olo-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-brand-api-openapi.yml
- filename: olo-promotions-api-openapi.yml
  format: yaml
  label: Olo Promotions API
  slug: olo-promotions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-promotions-api-openapi.yml
- filename: olo-rails-api-openapi.yml
  format: yaml
  label: Olo Rails API
  slug: olo-rails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-rails-api-openapi.yml
- filename: olo-users-api-openapi.yml
  format: yaml
  label: Olo Users API
  slug: olo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-users-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: olo.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: zendesk.com
  spf: true
hosts:
- cert_expires: Mar  9 13:47:32 2027 GMT
  host: www.olo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 16 11:40:21 2027 GMT
  host: olosupport.zendesk.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 16 21:17:16 2027 GMT
  host: developer.olo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Olo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Olo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Olo
provider_slug: olo
slug: olo-domain-security
source_filename: olo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.olo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 13:47:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: olosupport.zendesk.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 11:40:21 2027 GMT\n  hsts: null\n- host: developer.olo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 21:17:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: olo.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: zendesk.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/olo/security/olo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Food Service
- Restaurant
- Online Ordering
- Delivery
- Point-of-Sale
- Hospitality
- Payments
- Loyalty
- Marketing
---
