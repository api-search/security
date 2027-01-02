---
api_specs:
- filename: national-highway-traffic-safety-administration-equipment-api-openapi.yml
  format: yaml
  label: National Highway Traffic Safety Administration Equipment API
  slug: national-highway-traffic-safety-administration-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-highway-traffic-safety-administration/openapi/national-highway-traffic-safety-administration-equipment-api-openapi.yml
- filename: national-highway-traffic-safety-administration-makes-and-models-api-openapi.yml
  format: yaml
  label: National Highway Traffic Safety Administration Makes and Models API
  slug: national-highway-traffic-safety-administration-makes-and-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-highway-traffic-safety-administration/openapi/national-highway-traffic-safety-administration-makes-and-models-api-openapi.yml
- filename: national-highway-traffic-safety-administration-manufacturers-api-openapi.yml
  format: yaml
  label: National Highway Traffic Safety Administration Manufacturers API
  slug: national-highway-traffic-safety-administration-manufacturers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-highway-traffic-safety-administration/openapi/national-highway-traffic-safety-administration-manufacturers-api-openapi.yml
- filename: national-highway-traffic-safety-administration-reference-api-openapi.yml
  format: yaml
  label: National Highway Traffic Safety Administration Reference API
  slug: national-highway-traffic-safety-administration-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-highway-traffic-safety-administration/openapi/national-highway-traffic-safety-administration-reference-api-openapi.yml
- filename: national-highway-traffic-safety-administration-vehicle-types-api-openapi.yml
  format: yaml
  label: National Highway Traffic Safety Administration Vehicle Types API
  slug: national-highway-traffic-safety-administration-vehicle-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-highway-traffic-safety-administration/openapi/national-highway-traffic-safety-administration-vehicle-types-api-openapi.yml
- filename: national-highway-traffic-safety-administration-vin-decoding-api-openapi.yml
  format: yaml
  label: National Highway Traffic Safety Administration VIN Decoding API
  slug: national-highway-traffic-safety-administration-vin-decoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-highway-traffic-safety-administration/openapi/national-highway-traffic-safety-administration-vin-decoding-api-openapi.yml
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
  domain: nhtsa.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dot.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - microsoft
hosts:
- cert_expires: Jun 11 23:59:59 2027 GMT
  host: www.nhtsa.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 11 23:59:59 2027 GMT
  host: vpic.nhtsa.dot.gov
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
name: National Highway Traffic Safety Administration Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Highway Traffic Safety Administration, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: National Highway Traffic Safety Administration
provider_slug: national-highway-traffic-safety-administration
slug: national-highway-traffic-safety-administration-domain-security
source_filename: national-highway-traffic-safety-administration-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nhtsa.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 23:59:59 2027 GMT\n  hsts: null\n- host: vpic.nhtsa.dot.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nhtsa.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dot.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/national-highway-traffic-safety-administration/security/national-highway-traffic-safety-administration-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Safety
- Transportation
- Vehicles
---
