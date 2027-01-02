---
api_specs:
- filename: lexio-rent-catalogue-api-openapi.yml
  format: yaml
  label: Lexio Catalogue API
  slug: lexio-rent-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexio-rent/openapi/lexio-rent-catalogue-api-openapi.yml
- filename: lexio-rent-clients-api-openapi.yml
  format: yaml
  label: Lexio Clients API
  slug: lexio-rent-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexio-rent/openapi/lexio-rent-clients-api-openapi.yml
- filename: lexio-rent-d-part-et-retour-api-openapi.yml
  format: yaml
  label: Lexio Départ et retour API
  slug: lexio-rent-d-part-et-retour-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexio-rent/openapi/lexio-rent-d-part-et-retour-api-openapi.yml
- filename: lexio-rent-entretien-api-openapi.yml
  format: yaml
  label: Lexio Entretien API
  slug: lexio-rent-entretien-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexio-rent/openapi/lexio-rent-entretien-api-openapi.yml
- filename: lexio-rent-flotte-api-openapi.yml
  format: yaml
  label: Lexio Flotte API
  slug: lexio-rent-flotte-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexio-rent/openapi/lexio-rent-flotte-api-openapi.yml
- filename: lexio-rent-locations-api-openapi.yml
  format: yaml
  label: Lexio Locations API
  slug: lexio-rent-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexio-rent/openapi/lexio-rent-locations-api-openapi.yml
- filename: lexio-rent-modifications-api-openapi.yml
  format: yaml
  label: Lexio Modifications API
  slug: lexio-rent-modifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexio-rent/openapi/lexio-rent-modifications-api-openapi.yml
- filename: lexio-rent-offre-api-openapi.yml
  format: yaml
  label: Lexio Offre API
  slug: lexio-rent-offre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexio-rent/openapi/lexio-rent-offre-api-openapi.yml
- filename: lexio-rent-organisation-api-openapi.yml
  format: yaml
  label: Lexio Organisation API
  slug: lexio-rent-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexio-rent/openapi/lexio-rent-organisation-api-openapi.yml
- filename: lexio-rent-paiements-api-openapi.yml
  format: yaml
  label: Lexio Paiements API
  slug: lexio-rent-paiements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexio-rent/openapi/lexio-rent-paiements-api-openapi.yml
- filename: lexio-rent-tarification-api-openapi.yml
  format: yaml
  label: Lexio Tarification API
  slug: lexio-rent-tarification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexio-rent/openapi/lexio-rent-tarification-api-openapi.yml
- filename: lexio-rent-v-nements-api-openapi.yml
  format: yaml
  label: Lexio Événements API
  slug: lexio-rent-v-nements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexio-rent/openapi/lexio-rent-v-nements-api-openapi.yml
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
  domain: lexio.rent
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 00:15:27 2027 GMT
  host: lexio.rent
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 26 23:42:14 2027 GMT
  host: docs.lexio.rent
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  9 12:58:53 2027 GMT
  host: api.lexio.rent
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lexio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lexio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lexio
provider_slug: lexio-rent
slug: lexio-rent-domain-security
source_filename: lexio-rent-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lexio.rent\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 00:15:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.lexio.rent\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:42:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.lexio.rent\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 12:58:53 2027 GMT\n  hsts: null\ndomains:\n- domain: lexio.rent\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lexio-rent/security/lexio-rent-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Car Rental
- Software-as-a-Service
- Fleet Management
- French
- B2B
---
