---
api_specs:
- filename: basetrip-cities-api-openapi.yml
  format: yaml
  label: Basetrip Cities API
  slug: basetrip-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basetrip/openapi/basetrip-cities-api-openapi.yml
- filename: basetrip-cost-api-openapi.yml
  format: yaml
  label: Basetrip Cost API
  slug: basetrip-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basetrip/openapi/basetrip-cost-api-openapi.yml
- filename: basetrip-countries-api-openapi.yml
  format: yaml
  label: Basetrip Countries API
  slug: basetrip-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basetrip/openapi/basetrip-countries-api-openapi.yml
- filename: basetrip-health-api-openapi.yml
  format: yaml
  label: Basetrip Health API
  slug: basetrip-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basetrip/openapi/basetrip-health-api-openapi.yml
- filename: basetrip-phrases-api-openapi.yml
  format: yaml
  label: Basetrip Phrases API
  slug: basetrip-phrases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basetrip/openapi/basetrip-phrases-api-openapi.yml
- filename: basetrip-safety-api-openapi.yml
  format: yaml
  label: Basetrip Safety API
  slug: basetrip-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basetrip/openapi/basetrip-safety-api-openapi.yml
- filename: basetrip-visa-api-openapi.yml
  format: yaml
  label: Basetrip Visa API
  slug: basetrip-visa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basetrip/openapi/basetrip-visa-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thebasetrip.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 15:08:59 2027 GMT
  host: www.thebasetrip.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 15:09:01 2027 GMT
  host: api.thebasetrip.com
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
name: Basetrip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Basetrip, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Basetrip
provider_slug: basetrip
slug: basetrip-domain-security
source_filename: basetrip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thebasetrip.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:08:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.thebasetrip.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:09:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: thebasetrip.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/basetrip/security/basetrip-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cities
- Countries
- Health
- Safety
- Travel
- Visa
---
