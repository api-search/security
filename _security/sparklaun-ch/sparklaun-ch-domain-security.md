---
api_specs:
- filename: sparklaun-ch-compare-api-openapi.yml
  format: yaml
  label: SparkLaunch Compare API
  slug: sparklaun-ch-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparklaun-ch/openapi/sparklaun-ch-compare-api-openapi.yml
- filename: sparklaun-ch-facts-json-api-openapi.yml
  format: yaml
  label: SparkLaunch Facts.json API
  slug: sparklaun-ch-facts-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparklaun-ch/openapi/sparklaun-ch-facts-json-api-openapi.yml
- filename: sparklaun-ch-features-api-openapi.yml
  format: yaml
  label: SparkLaunch Features API
  slug: sparklaun-ch-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparklaun-ch/openapi/sparklaun-ch-features-api-openapi.yml
- filename: sparklaun-ch-pricing-api-openapi.yml
  format: yaml
  label: SparkLaunch Pricing API
  slug: sparklaun-ch-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparklaun-ch/openapi/sparklaun-ch-pricing-api-openapi.yml
- filename: sparklaun-ch-public-api-openapi.yml
  format: yaml
  label: SparkLaunch Public API
  slug: sparklaun-ch-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparklaun-ch/openapi/sparklaun-ch-public-api-openapi.yml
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
  domain: sparklaun.ch
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: sparklaun.ch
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
name: SparkLaunch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SparkLaunch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SparkLaunch
provider_slug: sparklaun-ch
slug: sparklaun-ch-domain-security
source_filename: sparklaun-ch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sparklaun.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sparklaun.ch\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sparklaun-ch/security/sparklaun-ch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Startups
- Incorporation
- Equity Management
- Artificial Intelligence
- Fundraising
---
