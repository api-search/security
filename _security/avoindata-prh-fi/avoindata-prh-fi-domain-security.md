---
api_specs:
- filename: avoindata-prh-fi-all-companies-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) All Companies API
  slug: avoindata-prh-fi-all-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-all-companies-api-openapi.yml
- filename: avoindata-prh-fi-all-financial-statements-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) All Financial Statements API
  slug: avoindata-prh-fi-all-financial-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-all-financial-statements-api-openapi.yml
- filename: avoindata-prh-fi-all-financials-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) All Financials API
  slug: avoindata-prh-fi-all-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-all-financials-api-openapi.yml
- filename: avoindata-prh-fi-companies-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) Companies API
  slug: avoindata-prh-fi-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-companies-api-openapi.yml
- filename: avoindata-prh-fi-description-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) Description API
  slug: avoindata-prh-fi-description-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-description-api-openapi.yml
- filename: avoindata-prh-fi-financial-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) Financial API
  slug: avoindata-prh-fi-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-financial-api-openapi.yml
- filename: avoindata-prh-fi-financials-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) Financials API
  slug: avoindata-prh-fi-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-financials-api-openapi.yml
- filename: avoindata-prh-fi-opendata-registered-notices-api-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) Opendata Registered Notices API
  slug: avoindata-prh-fi-opendata-registered-notices-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-opendata-registered-notices-api-api-openapi.yml
- filename: avoindata-prh-fi-post-codes-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) Post Codes API
  slug: avoindata-prh-fi-post-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-post-codes-api-openapi.yml
- filename: avoindata-prh-fi-publicnotices-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) Publicnotices API
  slug: avoindata-prh-fi-publicnotices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-publicnotices-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: prh.fi
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
  - microsoft
hosts:
- cert_expires: Jun 12 12:04:24 2027 GMT
  host: avoindata.prh.fi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PRH Open Data (Finland) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PRH Open Data (Finland), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: PRH Open Data (Finland)
provider_slug: avoindata-prh-fi
slug: avoindata-prh-fi-domain-security
source_filename: avoindata-prh-fi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: avoindata.prh.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 12 12:04:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: prh.fi\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/avoindata-prh-fi/security/avoindata-prh-fi-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Company
- Government
- Finland
- Business Registry
- Open Data
- Financial Statements
- XBRL
---
