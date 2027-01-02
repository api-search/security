---
api_specs:
- filename: arstdata-com-catalog-api-openapi.yml
  format: yaml
  label: ARST Data Catalog API
  slug: arstdata-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arstdata-com/openapi/arstdata-com-catalog-api-openapi.yml
- filename: arstdata-com-certificates-api-openapi.yml
  format: yaml
  label: ARST Data Certificates API
  slug: arstdata-com-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arstdata-com/openapi/arstdata-com-certificates-api-openapi.yml
- filename: arstdata-com-meta-api-openapi.yml
  format: yaml
  label: ARST Data Meta API
  slug: arstdata-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arstdata-com/openapi/arstdata-com-meta-api-openapi.yml
- filename: arstdata-com-valuation-api-openapi.yml
  format: yaml
  label: ARST Data Valuation API
  slug: arstdata-com-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arstdata-com/openapi/arstdata-com-valuation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: arstdata.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: www.arstdata.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ARST Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ARST Data, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ARST Data
provider_slug: arstdata-com
slug: arstdata-com-domain-security
source_filename: arstdata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.arstdata.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: arstdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arstdata-com/security/arstdata-com-domain-security.yml
summary_line: DMARC
tags:
- Company
- Automotive
- Valuation
- Data
---
