---
api_specs:
- filename: realtor-ca-destination-api-openapi.yml
  format: yaml
  label: REALTOR.ca Destination API
  slug: realtor-ca-destination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtor-ca/openapi/realtor-ca-destination-api-openapi.yml
- filename: realtor-ca-lead-api-openapi.yml
  format: yaml
  label: REALTOR.ca Lead API
  slug: realtor-ca-lead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtor-ca/openapi/realtor-ca-lead-api-openapi.yml
- filename: realtor-ca-member-api-openapi.yml
  format: yaml
  label: REALTOR.ca Member API
  slug: realtor-ca-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtor-ca/openapi/realtor-ca-member-api-openapi.yml
- filename: realtor-ca-office-api-openapi.yml
  format: yaml
  label: REALTOR.ca Office API
  slug: realtor-ca-office-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtor-ca/openapi/realtor-ca-office-api-openapi.yml
- filename: realtor-ca-openhouse-api-openapi.yml
  format: yaml
  label: REALTOR.ca Open House API
  slug: realtor-ca-openhouse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtor-ca/openapi/realtor-ca-openhouse-api-openapi.yml
- filename: realtor-ca-property-api-openapi.yml
  format: yaml
  label: REALTOR.ca Property API
  slug: realtor-ca-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtor-ca/openapi/realtor-ca-property-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: realtor.ca
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - globalsign
  - google
  - microsoft
  - openai
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crea.ca
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - stripe
  - twilio
hosts:
- cert_expires: Mar 10 02:29:13 2027 GMT
  host: www.realtor.ca
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 07:34:47 2027 GMT
  host: www.crea.ca
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  8 23:59:59 2027 GMT
  host: ddfapi-docs.realtor.ca
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: REALTOR.ca Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for REALTOR.ca, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: REALTOR.ca
provider_slug: realtor-ca
slug: realtor-ca-domain-security
source_filename: realtor-ca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.realtor.ca\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 02:29:13 2027 GMT\n  hsts: null\n- host: www.crea.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 07:34:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ddfapi-docs.realtor.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: realtor.ca\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n \
  \ bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: crea.ca\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - stripe\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/realtor-ca/security/realtor-ca-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Canada
- Property Listings
- MLS
- RESO
- IDX
- Listing Syndication
- PropTech
- OData
- Rentals
---
