---
api_specs:
- filename: groo-cz-aktuality-api-openapi.yml
  format: yaml
  label: GROO reality Aktuality API
  slug: groo-cz-aktuality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groo-cz/openapi/groo-cz-aktuality-api-openapi.yml
- filename: groo-cz-ciselniky-api-openapi.yml
  format: yaml
  label: GROO reality Ciselniky API
  slug: groo-cz-ciselniky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groo-cz/openapi/groo-cz-ciselniky-api-openapi.yml
- filename: groo-cz-kontakt-api-openapi.yml
  format: yaml
  label: GROO reality Kontakt API
  slug: groo-cz-kontakt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groo-cz/openapi/groo-cz-kontakt-api-openapi.yml
- filename: groo-cz-nabidky-api-openapi.yml
  format: yaml
  label: GROO reality Nabidky API
  slug: groo-cz-nabidky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groo-cz/openapi/groo-cz-nabidky-api-openapi.yml
- filename: groo-cz-poptavky-api-openapi.yml
  format: yaml
  label: GROO reality Poptavky API
  slug: groo-cz-poptavky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groo-cz/openapi/groo-cz-poptavky-api-openapi.yml
- filename: groo-cz-projekty-api-openapi.yml
  format: yaml
  label: GROO reality Projekty API
  slug: groo-cz-projekty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groo-cz/openapi/groo-cz-projekty-api-openapi.yml
- filename: groo-cz-reference-api-openapi.yml
  format: yaml
  label: GROO reality Reference API
  slug: groo-cz-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groo-cz/openapi/groo-cz-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: groo.cz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 15 18:00:46 2027 GMT
  host: www.groo.cz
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
name: GROO reality Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GROO reality, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: GROO reality
provider_slug: groo-cz
slug: groo-cz-domain-security
source_filename: groo-cz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.groo.cz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 18:00:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: groo.cz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/groo-cz/security/groo-cz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Real Estate
- Brokerage
- Prague
- Property Listings
---
