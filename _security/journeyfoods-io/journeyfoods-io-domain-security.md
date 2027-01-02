---
api_specs:
- filename: journeyfoods-io-admin-api-openapi.yml
  format: yaml
  label: Journey Foods Admin API
  slug: journeyfoods-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-admin-api-openapi.yml
- filename: journeyfoods-io-allergens-api-openapi.yml
  format: yaml
  label: Journey Foods Allergens API
  slug: journeyfoods-io-allergens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-allergens-api-openapi.yml
- filename: journeyfoods-io-authentication-api-openapi.yml
  format: yaml
  label: Journey Foods Authentication API
  slug: journeyfoods-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-authentication-api-openapi.yml
- filename: journeyfoods-io-default-api-openapi.yml
  format: yaml
  label: Journey Foods Default API
  slug: journeyfoods-io-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-default-api-openapi.yml
- filename: journeyfoods-io-developer-api-openapi.yml
  format: yaml
  label: Journey Foods Developer API
  slug: journeyfoods-io-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-developer-api-openapi.yml
- filename: journeyfoods-io-developer-management-api-openapi.yml
  format: yaml
  label: Journey Foods Developer Management API
  slug: journeyfoods-io-developer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-developer-management-api-openapi.yml
- filename: journeyfoods-io-formulation-api-openapi.yml
  format: yaml
  label: Journey Foods Formulation API
  slug: journeyfoods-io-formulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-formulation-api-openapi.yml
- filename: journeyfoods-io-ingredients-api-openapi.yml
  format: yaml
  label: Journey Foods Ingredients API
  slug: journeyfoods-io-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-ingredients-api-openapi.yml
- filename: journeyfoods-io-nutrients-api-openapi.yml
  format: yaml
  label: Journey Foods Nutrients API
  slug: journeyfoods-io-nutrients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-nutrients-api-openapi.yml
- filename: journeyfoods-io-products-api-openapi.yml
  format: yaml
  label: Journey Foods Products API
  slug: journeyfoods-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-products-api-openapi.yml
- filename: journeyfoods-io-public-services-api-openapi.yml
  format: yaml
  label: Journey Foods Public Services API
  slug: journeyfoods-io-public-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-public-services-api-openapi.yml
- filename: journeyfoods-io-users-api-openapi.yml
  format: yaml
  label: Journey Foods Users API
  slug: journeyfoods-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: journeyfoods.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - stripe
hosts:
- cert_expires: Mar 11 17:06:01 2027 GMT
  host: journeyfoods.io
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
name: Journey Foods Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Journey Foods, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Journey Foods
provider_slug: journeyfoods-io
slug: journeyfoods-io-domain-security
source_filename: journeyfoods-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: journeyfoods.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 17:06:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: journeyfoods.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/journeyfoods-io/security/journeyfoods-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Food
- Consumer Packaged Goods
- Supply Chain
- Ingredients
- Nutrition
- Artificial Intelligence
---
