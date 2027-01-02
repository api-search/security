---
api_specs:
- filename: listar-fr-api-keys-api-openapi.yml
  format: yaml
  label: Listar API Keys API
  slug: listar-fr-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listar-fr/openapi/listar-fr-api-keys-api-openapi.yml
- filename: listar-fr-company-enrichment-api-openapi.yml
  format: yaml
  label: Listar Company Enrichment API
  slug: listar-fr-company-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listar-fr/openapi/listar-fr-company-enrichment-api-openapi.yml
- filename: listar-fr-company-search-api-openapi.yml
  format: yaml
  label: Listar Company Search API
  slug: listar-fr-company-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listar-fr/openapi/listar-fr-company-search-api-openapi.yml
- filename: listar-fr-credit-api-openapi.yml
  format: yaml
  label: Listar Credit API
  slug: listar-fr-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listar-fr/openapi/listar-fr-credit-api-openapi.yml
- filename: listar-fr-people-search-api-openapi.yml
  format: yaml
  label: Listar People Search API
  slug: listar-fr-people-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listar-fr/openapi/listar-fr-people-search-api-openapi.yml
- filename: listar-fr-person-enrichment-api-openapi.yml
  format: yaml
  label: Listar Person Enrichment API
  slug: listar-fr-person-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listar-fr/openapi/listar-fr-person-enrichment-api-openapi.yml
- filename: listar-fr-webhooks-api-openapi.yml
  format: yaml
  label: Listar Webhooks API
  slug: listar-fr-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listar-fr/openapi/listar-fr-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: listar.fr
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
hosts:
- cert_expires: Jun 27 09:00:10 2027 GMT
  host: listar.fr
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 28 00:14:51 2027 GMT
  host: api.listar.fr
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Listar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Listar, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Listar
provider_slug: listar-fr
slug: listar-fr-domain-security
source_filename: listar-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: listar.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 09:00:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.listar.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 28 00:14:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: listar.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/listar-fr/security/listar-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B
- Data Enrichment
- Sales
- Marketing
- Data
---
