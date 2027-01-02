---
api_specs:
- filename: dog-ceo-breed-api-openapi.yml
  format: yaml
  label: Dog CEO Breed API
  slug: dog-ceo-breed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dog-ceo/openapi/dog-ceo-breed-api-openapi.yml
- filename: dog-ceo-breeds-api-openapi.yml
  format: yaml
  label: Dog CEO Breeds API
  slug: dog-ceo-breeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dog-ceo/openapi/dog-ceo-breeds-api-openapi.yml
- filename: dog-ceo-random-api-openapi.yml
  format: yaml
  label: Dog CEO Random API
  slug: dog-ceo-random-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dog-ceo/openapi/dog-ceo-random-api-openapi.yml
- filename: dog-ceo-sub-breed-api-openapi.yml
  format: yaml
  label: Dog CEO Sub-Breed API
  slug: dog-ceo-sub-breed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dog-ceo/openapi/dog-ceo-sub-breed-api-openapi.yml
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
  domain: dog.ceo
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 12:21:57 2027 GMT
  host: dog.ceo
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dog CEO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dog CEO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dog CEO
provider_slug: dog-ceo
slug: dog-ceo-domain-security
source_filename: dog-ceo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dog.ceo\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:21:57 2027 GMT\n  hsts: false\ndomains:\n- domain: dog.ceo\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dog-ceo/security/dog-ceo-domain-security.yml
summary_line: TLSv1.3
tags:
- Dogs
- Image
- Animals
- Open Source
- Machine Learning
- Education
---
