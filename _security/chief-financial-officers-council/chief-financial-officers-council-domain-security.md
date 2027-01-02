---
api_specs:
- filename: chief-financial-officers-council-agencies-api-openapi.yml
  format: yaml
  label: Chief Financial Officers Council Agencies API
  slug: chief-financial-officers-council-agencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chief-financial-officers-council/openapi/chief-financial-officers-council-agencies-api-openapi.yml
- filename: chief-financial-officers-council-awards-api-openapi.yml
  format: yaml
  label: Chief Financial Officers Council Awards API
  slug: chief-financial-officers-council-awards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chief-financial-officers-council/openapi/chief-financial-officers-council-awards-api-openapi.yml
- filename: chief-financial-officers-council-downloads-api-openapi.yml
  format: yaml
  label: Chief Financial Officers Council Downloads API
  slug: chief-financial-officers-council-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chief-financial-officers-council/openapi/chief-financial-officers-council-downloads-api-openapi.yml
- filename: chief-financial-officers-council-federal-accounts-api-openapi.yml
  format: yaml
  label: Chief Financial Officers Council Federal Accounts API
  slug: chief-financial-officers-council-federal-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chief-financial-officers-council/openapi/chief-financial-officers-council-federal-accounts-api-openapi.yml
- filename: chief-financial-officers-council-recipients-api-openapi.yml
  format: yaml
  label: Chief Financial Officers Council Recipients API
  slug: chief-financial-officers-council-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chief-financial-officers-council/openapi/chief-financial-officers-council-recipients-api-openapi.yml
- filename: chief-financial-officers-council-references-api-openapi.yml
  format: yaml
  label: Chief Financial Officers Council References API
  slug: chief-financial-officers-council-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chief-financial-officers-council/openapi/chief-financial-officers-council-references-api-openapi.yml
- filename: chief-financial-officers-council-search-api-openapi.yml
  format: yaml
  label: Chief Financial Officers Council Search API
  slug: chief-financial-officers-council-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chief-financial-officers-council/openapi/chief-financial-officers-council-search-api-openapi.yml
- filename: chief-financial-officers-council-subawards-api-openapi.yml
  format: yaml
  label: Chief Financial Officers Council Subawards API
  slug: chief-financial-officers-council-subawards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chief-financial-officers-council/openapi/chief-financial-officers-council-subawards-api-openapi.yml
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
  domain: cfo.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: usaspending.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.cfo.gov
  https: false
  https_record:
    present: false
- cert_expires: Feb  1 03:46:59 2027 GMT
  host: api.usaspending.gov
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
name: Chief Financial Officers Council Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chief Financial Officers Council, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Chief Financial Officers Council
provider_slug: chief-financial-officers-council
slug: chief-financial-officers-council-domain-security
source_filename: chief-financial-officers-council-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cfo.gov\n  https_record:\n    present: false\n  https: false\n- host: api.usaspending.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:46:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cfo.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: usaspending.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/chief-financial-officers-council/security/chief-financial-officers-council-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Financial Management
- Federal Government
- Finance
- Government
- OMB
- Treasury
---
