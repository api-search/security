---
api_specs:
- filename: datocapital-com-account-api-openapi.yml
  format: yaml
  label: Dato Capital Account API
  slug: datocapital-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datocapital-com/openapi/datocapital-com-account-api-openapi.yml
- filename: datocapital-com-companies-api-openapi.yml
  format: yaml
  label: Dato Capital Companies API
  slug: datocapital-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datocapital-com/openapi/datocapital-com-companies-api-openapi.yml
- filename: datocapital-com-filings-api-openapi.yml
  format: yaml
  label: Dato Capital Filings API
  slug: datocapital-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datocapital-com/openapi/datocapital-com-filings-api-openapi.yml
- filename: datocapital-com-health-api-openapi.yml
  format: yaml
  label: Dato Capital Health API
  slug: datocapital-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datocapital-com/openapi/datocapital-com-health-api-openapi.yml
- filename: datocapital-com-individuals-api-openapi.yml
  format: yaml
  label: Dato Capital Individuals API
  slug: datocapital-com-individuals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datocapital-com/openapi/datocapital-com-individuals-api-openapi.yml
- filename: datocapital-com-reference-api-openapi.yml
  format: yaml
  label: Dato Capital Reference API
  slug: datocapital-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datocapital-com/openapi/datocapital-com-reference-api-openapi.yml
- filename: datocapital-com-suggest-api-openapi.yml
  format: yaml
  label: Dato Capital Suggest API
  slug: datocapital-com-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datocapital-com/openapi/datocapital-com-suggest-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: datocapital.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 03:35:36 2027 GMT
  host: datocapital.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 07:36:36 2027 GMT
  host: api.datocapital.com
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
name: Dato Capital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dato Capital, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Dato Capital
provider_slug: datocapital-com
slug: datocapital-com-domain-security
source_filename: datocapital-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datocapital.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:35:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.datocapital.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 07:36:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: datocapital.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datocapital-com/security/datocapital-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Data
- Search
- Compliance
- Due Diligence
---
