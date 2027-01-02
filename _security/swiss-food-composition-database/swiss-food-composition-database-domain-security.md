---
api_specs:
- filename: swiss-food-composition-database-data-api-openapi.yml
  format: yaml
  label: Swiss Food Composition Database Data API
  slug: swiss-food-composition-database-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swiss-food-composition-database/openapi/swiss-food-composition-database-data-api-openapi.yml
- filename: swiss-food-composition-database-stats-api-openapi.yml
  format: yaml
  label: Swiss Food Composition Database Stats API
  slug: swiss-food-composition-database-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swiss-food-composition-database/openapi/swiss-food-composition-database-stats-api-openapi.yml
- filename: swiss-food-composition-database-system-api-openapi.yml
  format: yaml
  label: Swiss Food Composition Database System API
  slug: swiss-food-composition-database-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swiss-food-composition-database/openapi/swiss-food-composition-database-system-api-openapi.yml
- filename: swiss-food-composition-database-system-configuration-api-openapi.yml
  format: yaml
  label: Swiss Food Composition Database system configuration API
  slug: swiss-food-composition-database-system-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swiss-food-composition-database/openapi/swiss-food-composition-database-system-configuration-api-openapi.yml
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
  domain: naehrwertdaten.ch
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: foodcase-services.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 13:01:28 2027 GMT
  host: naehrwertdaten.ch
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 13:00:41 2027 GMT
  host: api.webapp.prod.blv.foodcase-services.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Swiss Food Composition Database Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swiss Food Composition Database, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Swiss Food Composition Database
provider_slug: swiss-food-composition-database
slug: swiss-food-composition-database-domain-security
source_filename: swiss-food-composition-database-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: naehrwertdaten.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 13:01:28 2027 GMT\n  hsts: false\n- host: api.webapp.prod.blv.foodcase-services.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 13:00:41 2027 GMT\n  hsts: false\ndomains:\n- domain: naehrwertdaten.ch\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: foodcase-services.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swiss-food-composition-database/security/swiss-food-composition-database-domain-security.yml
summary_line: TLSv1.3
tags:
- Food
- Nutrition
- Food Composition
- Health
- Open Data
- Government
- Switzerland
- Reference Data
- Public Sector
- Research
---
