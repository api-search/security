---
api_specs:
- filename: edgrapi-activist-api-openapi.yml
  format: yaml
  label: Paper and Beyond Activist API
  slug: edgrapi-activist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgrapi/openapi/edgrapi-activist-api-openapi.yml
- filename: edgrapi-events-api-openapi.yml
  format: yaml
  label: Paper and Beyond Events API
  slug: edgrapi-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgrapi/openapi/edgrapi-events-api-openapi.yml
- filename: edgrapi-filings-api-openapi.yml
  format: yaml
  label: Paper and Beyond Filings API
  slug: edgrapi-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgrapi/openapi/edgrapi-filings-api-openapi.yml
- filename: edgrapi-fundamentals-api-openapi.yml
  format: yaml
  label: Paper and Beyond Fundamentals API
  slug: edgrapi-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgrapi/openapi/edgrapi-fundamentals-api-openapi.yml
- filename: edgrapi-government-api-openapi.yml
  format: yaml
  label: Paper and Beyond Government API
  slug: edgrapi-government-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgrapi/openapi/edgrapi-government-api-openapi.yml
- filename: edgrapi-holdings-api-openapi.yml
  format: yaml
  label: Paper and Beyond Holdings API
  slug: edgrapi-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgrapi/openapi/edgrapi-holdings-api-openapi.yml
- filename: edgrapi-insider-api-openapi.yml
  format: yaml
  label: Paper and Beyond Insider API
  slug: edgrapi-insider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgrapi/openapi/edgrapi-insider-api-openapi.yml
- filename: edgrapi-meta-api-openapi.yml
  format: yaml
  label: Paper and Beyond Meta API
  slug: edgrapi-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgrapi/openapi/edgrapi-meta-api-openapi.yml
- filename: edgrapi-reference-api-openapi.yml
  format: yaml
  label: Paper and Beyond Reference API
  slug: edgrapi-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgrapi/openapi/edgrapi-reference-api-openapi.yml
- filename: edgrapi-search-api-openapi.yml
  format: yaml
  label: Paper and Beyond Search API
  slug: edgrapi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgrapi/openapi/edgrapi-search-api-openapi.yml
- filename: edgrapi-webhooks-api-openapi.yml
  format: yaml
  label: Paper and Beyond Webhooks API
  slug: edgrapi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgrapi/openapi/edgrapi-webhooks-api-openapi.yml
- filename: edgrapi-xbrl-api-openapi.yml
  format: yaml
  label: Paper and Beyond Xbrl API
  slug: edgrapi-xbrl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgrapi/openapi/edgrapi-xbrl-api-openapi.yml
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
  domain: edgrapi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 15:49:25 2027 GMT
  host: edgrapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Paper and Beyond Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paper and Beyond, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Paper and Beyond
provider_slug: edgrapi
slug: edgrapi-domain-security
source_filename: edgrapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: edgrapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:49:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: edgrapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/edgrapi/security/edgrapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Government
- Artificial Intelligence
---
