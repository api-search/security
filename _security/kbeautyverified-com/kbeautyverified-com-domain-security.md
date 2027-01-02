---
api_specs:
- filename: kbeautyverified-com-ask-api-openapi.yml
  format: yaml
  label: KBeauty Verified Ask API
  slug: kbeautyverified-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kbeautyverified-com/openapi/kbeautyverified-com-ask-api-openapi.yml
- filename: kbeautyverified-com-check-api-openapi.yml
  format: yaml
  label: KBeauty Verified Check API
  slug: kbeautyverified-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kbeautyverified-com/openapi/kbeautyverified-com-check-api-openapi.yml
- filename: kbeautyverified-com-ingredients-api-openapi.yml
  format: yaml
  label: KBeauty Verified Ingredients API
  slug: kbeautyverified-com-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kbeautyverified-com/openapi/kbeautyverified-com-ingredients-api-openapi.yml
- filename: kbeautyverified-com-products-api-openapi.yml
  format: yaml
  label: KBeauty Verified Products API
  slug: kbeautyverified-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kbeautyverified-com/openapi/kbeautyverified-com-products-api-openapi.yml
- filename: kbeautyverified-com-recalls-api-openapi.yml
  format: yaml
  label: KBeauty Verified Recalls API
  slug: kbeautyverified-com-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kbeautyverified-com/openapi/kbeautyverified-com-recalls-api-openapi.yml
- filename: kbeautyverified-com-sources-api-openapi.yml
  format: yaml
  label: KBeauty Verified Sources API
  slug: kbeautyverified-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kbeautyverified-com/openapi/kbeautyverified-com-sources-api-openapi.yml
- filename: kbeautyverified-com-updates-api-openapi.yml
  format: yaml
  label: KBeauty Verified Updates API
  slug: kbeautyverified-com-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kbeautyverified-com/openapi/kbeautyverified-com-updates-api-openapi.yml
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
  domain: kbeautyverified.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 16:18:07 2027 GMT
  host: kbeautyverified.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: KBeauty Verified Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KBeauty Verified, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: KBeauty Verified
provider_slug: kbeautyverified-com
slug: kbeautyverified-com-domain-security
source_filename: kbeautyverified-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kbeautyverified.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:18:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kbeautyverified.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kbeautyverified-com/security/kbeautyverified-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cosmetics
- Regulatory Compliance
- Ingredient checker
- K-Beauty
- Export compliance
- Recalls
---
