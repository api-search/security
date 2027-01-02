---
api_specs:
- filename: bnsf-automotive-api-openapi.yml
  format: yaml
  label: BNSF AUTOMOTIVE API
  slug: bnsf-automotive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bnsf/openapi/bnsf-automotive-api-openapi.yml
- filename: bnsf-carload-api-openapi.yml
  format: yaml
  label: BNSF CARLOAD API
  slug: bnsf-carload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bnsf/openapi/bnsf-carload-api-openapi.yml
- filename: bnsf-intermodal-api-openapi.yml
  format: yaml
  label: BNSF INTERMODAL API
  slug: bnsf-intermodal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bnsf/openapi/bnsf-intermodal-api-openapi.yml
- filename: bnsf-requests-api-openapi.yml
  format: yaml
  label: BNSF Requests API
  slug: bnsf-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bnsf/openapi/bnsf-requests-api-openapi.yml
- filename: bnsf-trains-api-openapi.yml
  format: yaml
  label: BNSF TRAINS API
  slug: bnsf-trains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bnsf/openapi/bnsf-trains-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: bnsf.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar 27 19:55:48 2027 GMT
  host: www.bnsf.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May 29 16:33:26 2027 GMT
  host: api.bnsf.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BNSF Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BNSF, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: BNSF
provider_slug: bnsf
slug: bnsf-domain-security
source_filename: bnsf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bnsf.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 27 19:55:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bnsf.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 16:33:26 2027 GMT\n  hsts: null\ndomains:\n- domain: bnsf.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bnsf/security/bnsf-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Freight
- Railroad
- Rail
- Shipping
- Trains
- Intermodal
- Logistics
- Supply Chain
- Transportation
---
