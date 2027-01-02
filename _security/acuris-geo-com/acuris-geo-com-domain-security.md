---
api_specs:
- filename: acuris-geo-com-account-api-openapi.yml
  format: yaml
  label: acuris-geo-com Account API
  slug: acuris-geo-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-account-api-openapi.yml
- filename: acuris-geo-com-billing-api-openapi.yml
  format: yaml
  label: acuris-geo-com Billing API
  slug: acuris-geo-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-billing-api-openapi.yml
- filename: acuris-geo-com-config-api-openapi.yml
  format: yaml
  label: acuris-geo-com Config API
  slug: acuris-geo-com-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-config-api-openapi.yml
- filename: acuris-geo-com-geocoding-api-openapi.yml
  format: yaml
  label: acuris-geo-com Geocoding API
  slug: acuris-geo-com-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-geocoding-api-openapi.yml
- filename: acuris-geo-com-postcode-lookup-api-openapi.yml
  format: yaml
  label: acuris-geo-com Postcode lookup API
  slug: acuris-geo-com-postcode-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-postcode-lookup-api-openapi.yml
- filename: acuris-geo-com-suggest-api-openapi.yml
  format: yaml
  label: acuris-geo-com Suggest API
  slug: acuris-geo-com-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-suggest-api-openapi.yml
- filename: acuris-geo-com-validation-api-openapi.yml
  format: yaml
  label: acuris-geo-com Validation API
  slug: acuris-geo-com-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-validation-api-openapi.yml
- filename: acuris-geo-com-versioned-aliases-v1-api-openapi.yml
  format: yaml
  label: acuris-geo-com Versioned aliases (v1) API
  slug: acuris-geo-com-versioned-aliases-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-versioned-aliases-v1-api-openapi.yml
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
  domain: acuris-geo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 23 15:06:38 2027 GMT
  host: acuris-geo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 15:38:57 2027 GMT
  host: api.acuris-geo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 06:14:08 2027 GMT
  host: paf.acuris-geo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: acuris-geo-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for acuris-geo-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: acuris-geo-com
provider_slug: acuris-geo-com
slug: acuris-geo-com-domain-security
source_filename: acuris-geo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acuris-geo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:06:38 2027 GMT\n  hsts: false\n- host: api.acuris-geo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 15:38:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: paf.acuris-geo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 06:14:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: acuris-geo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acuris-geo-com/security/acuris-geo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Geocoding
- Address Validation
- Location Data
---
