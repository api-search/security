---
api_specs:
- filename: naturkompass24-de-anderungen-api-openapi.yml
  format: yaml
  label: Naturkompass24 Änderungen API
  slug: naturkompass24-de-anderungen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-anderungen-api-openapi.yml
- filename: naturkompass24-de-arzneipflanzen-api-openapi.yml
  format: yaml
  label: Naturkompass24 Arzneipflanzen API
  slug: naturkompass24-de-arzneipflanzen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-arzneipflanzen-api-openapi.yml
- filename: naturkompass24-de-bonus-api-openapi.yml
  format: yaml
  label: Naturkompass24 Bonus API
  slug: naturkompass24-de-bonus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-bonus-api-openapi.yml
- filename: naturkompass24-de-erstattung-api-openapi.yml
  format: yaml
  label: Naturkompass24 Erstattung API
  slug: naturkompass24-de-erstattung-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-erstattung-api-openapi.yml
- filename: naturkompass24-de-evidenz-api-openapi.yml
  format: yaml
  label: Naturkompass24 Evidenz API
  slug: naturkompass24-de-evidenz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-evidenz-api-openapi.yml
- filename: naturkompass24-de-kassen-api-openapi.yml
  format: yaml
  label: Naturkompass24 Kassen API
  slug: naturkompass24-de-kassen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-kassen-api-openapi.yml
- filename: naturkompass24-de-quellen-api-openapi.yml
  format: yaml
  label: Naturkompass24 Quellen API
  slug: naturkompass24-de-quellen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-quellen-api-openapi.yml
- filename: naturkompass24-de-suche-und-antwort-api-openapi.yml
  format: yaml
  label: Naturkompass24 Suche und Antwort API
  slug: naturkompass24-de-suche-und-antwort-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-suche-und-antwort-api-openapi.yml
- filename: naturkompass24-de-verfahren-api-openapi.yml
  format: yaml
  label: Naturkompass24 Verfahren API
  slug: naturkompass24-de-verfahren-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-verfahren-api-openapi.yml
- filename: naturkompass24-de-verzeichnis-api-openapi.yml
  format: yaml
  label: Naturkompass24 Verzeichnis API
  slug: naturkompass24-de-verzeichnis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-verzeichnis-api-openapi.yml
- filename: naturkompass24-de-abzug-api-openapi.yml
  format: yaml
  label: Naturkompass24 Abzug API
  slug: naturkompass24-de-abzug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-abzug-api-openapi.yml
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
  domain: naturkompass24.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 15:41:39 2027 GMT
  host: naturkompass24.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 12:40:42 2027 GMT
  host: api.naturkompass24.de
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
name: Naturkompass24 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Naturkompass24, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Naturkompass24
provider_slug: naturkompass24-de
slug: naturkompass24-de-domain-security
source_filename: naturkompass24-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: naturkompass24.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 15:41:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.naturkompass24.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 12:40:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: naturkompass24.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/naturkompass24-de/security/naturkompass24-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health
- Insurance
- Germany
- Natural Medicine
---
