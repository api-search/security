---
api_specs:
- filename: commonelements-com-aggregates-and-compliance-api-openapi.yml
  format: yaml
  label: Common Elements Aggregates and compliance API
  slug: commonelements-com-aggregates-and-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-aggregates-and-compliance-api-openapi.yml
- filename: commonelements-com-association-resources-api-openapi.yml
  format: yaml
  label: Common Elements Association resources API
  slug: commonelements-com-association-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-association-resources-api-openapi.yml
- filename: commonelements-com-associations-api-openapi.yml
  format: yaml
  label: Common Elements Associations API
  slug: commonelements-com-associations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-associations-api-openapi.yml
- filename: commonelements-com-bulk-delivery-api-openapi.yml
  format: yaml
  label: Common Elements Bulk delivery API
  slug: commonelements-com-bulk-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-bulk-delivery-api-openapi.yml
- filename: commonelements-com-bulk-export-api-openapi.yml
  format: yaml
  label: Common Elements Bulk export API
  slug: commonelements-com-bulk-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-bulk-export-api-openapi.yml
- filename: commonelements-com-change-feed-api-openapi.yml
  format: yaml
  label: Common Elements Change feed API
  slug: commonelements-com-change-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-change-feed-api-openapi.yml
- filename: commonelements-com-cross-association-collections-api-openapi.yml
  format: yaml
  label: Common Elements Cross-association collections API
  slug: commonelements-com-cross-association-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-cross-association-collections-api-openapi.yml
- filename: commonelements-com-dataset-catalog-api-openapi.yml
  format: yaml
  label: Common Elements Dataset catalog API
  slug: commonelements-com-dataset-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-dataset-catalog-api-openapi.yml
- filename: commonelements-com-meta-api-openapi.yml
  format: yaml
  label: Common Elements Meta API
  slug: commonelements-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-meta-api-openapi.yml
- filename: commonelements-com-professionals-and-licenses-api-openapi.yml
  format: yaml
  label: Common Elements Professionals and licenses API
  slug: commonelements-com-professionals-and-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-professionals-and-licenses-api-openapi.yml
- filename: commonelements-com-statutes-api-openapi.yml
  format: yaml
  label: Common Elements Statutes API
  slug: commonelements-com-statutes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-statutes-api-openapi.yml
- filename: commonelements-com-vendors-api-openapi.yml
  format: yaml
  label: Common Elements Vendors API
  slug: commonelements-com-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-vendors-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: commonelements.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 26 05:24:38 2027 GMT
  host: commonelements.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Common Elements Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Common Elements, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Common Elements
provider_slug: commonelements-com
slug: commonelements-com-domain-security
source_filename: commonelements-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: commonelements.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 05:24:38 2027 GMT\n  hsts: null\ndomains:\n- domain: commonelements.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/commonelements-com/security/commonelements-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- HOA
- Community Associations
- Real Estate
- PropTech
- Property Data
- Compliance
- Flood Risk
---
