---
api_specs:
- filename: tradera-auth-api-openapi.yml
  format: yaml
  label: Tradera Auth API
  slug: tradera-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-auth-api-openapi.yml
- filename: tradera-buyer-api-openapi.yml
  format: yaml
  label: Tradera Buyer API
  slug: tradera-buyer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-buyer-api-openapi.yml
- filename: tradera-categories-api-openapi.yml
  format: yaml
  label: Tradera Categories API
  slug: tradera-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-categories-api-openapi.yml
- filename: tradera-items-api-openapi.yml
  format: yaml
  label: Tradera Items API
  slug: tradera-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-items-api-openapi.yml
- filename: tradera-listings-api-openapi.yml
  format: yaml
  label: Tradera Listings API
  slug: tradera-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-listings-api-openapi.yml
- filename: tradera-orders-api-openapi.yml
  format: yaml
  label: Tradera Orders API
  slug: tradera-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-orders-api-openapi.yml
- filename: tradera-program-api-openapi.yml
  format: yaml
  label: Tradera Program API
  slug: tradera-program-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-program-api-openapi.yml
- filename: tradera-reference-data-api-openapi.yml
  format: yaml
  label: Tradera Reference Data API
  slug: tradera-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-reference-data-api-openapi.yml
- filename: tradera-search-api-openapi.yml
  format: yaml
  label: Tradera Search API
  slug: tradera-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-search-api-openapi.yml
- filename: tradera-tradera-api-services-core-api-openapi.yml
  format: yaml
  label: Tradera Tradera.Api.Services.Core API
  slug: tradera-tradera-api-services-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-tradera-api-services-core-api-openapi.yml
- filename: tradera-users-api-openapi.yml
  format: yaml
  label: Tradera Users API
  slug: tradera-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-users-api-openapi.yml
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
  domain: tradera.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Jan 19 19:21:14 2027 GMT
  host: tradera.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  5 09:06:48 2027 GMT
  host: api.tradera.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tradera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tradera, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tradera
provider_slug: tradera
slug: tradera-domain-security
source_filename: tradera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tradera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 19:21:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tradera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 09:06:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tradera.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradera/security/tradera-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketplace
- E-Commerce
- Secondhand
- Auctions
- Sweden
---
