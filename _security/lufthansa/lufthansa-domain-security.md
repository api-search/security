---
api_specs:
- filename: lufthansa-cargo-api-openapi.yml
  format: yaml
  label: Lufthansa Cargo API
  slug: lufthansa-cargo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lufthansa/openapi/lufthansa-cargo-api-openapi.yml
- filename: lufthansa-offers-api-openapi.yml
  format: yaml
  label: Lufthansa Offers API
  slug: lufthansa-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lufthansa/openapi/lufthansa-offers-api-openapi.yml
- filename: lufthansa-operations-api-openapi.yml
  format: yaml
  label: Lufthansa Operations API
  slug: lufthansa-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lufthansa/openapi/lufthansa-operations-api-openapi.yml
- filename: lufthansa-reference-data-api-openapi.yml
  format: yaml
  label: Lufthansa Reference Data API
  slug: lufthansa-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lufthansa/openapi/lufthansa-reference-data-api-openapi.yml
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
  domain: lufthansagroup.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: lufthansa.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: May  5 23:59:59 2027 GMT
  host: www.lufthansagroup.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: developer.lufthansa.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: api.lufthansa.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lufthansa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lufthansa, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Lufthansa
provider_slug: lufthansa
slug: lufthansa-domain-security
source_filename: lufthansa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lufthansagroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: null\n- host: developer.lufthansa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: false\n- host: api.lufthansa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lufthansagroup.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: lufthansa.com\n\
  \  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lufthansa/security/lufthansa-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Airlines
- Travel
- Aviation
- Flights
---
