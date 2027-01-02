---
api_specs:
- filename: 3gppscout-com-analysis-api-openapi.yml
  format: yaml
  label: 3GPP Scout Analysis API
  slug: 3gppscout-com-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-analysis-api-openapi.yml
- filename: 3gppscout-com-documents-api-openapi.yml
  format: yaml
  label: 3GPP Scout Documents API
  slug: 3gppscout-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-documents-api-openapi.yml
- filename: 3gppscout-com-follow-api-openapi.yml
  format: yaml
  label: 3GPP Scout Follow API
  slug: 3gppscout-com-follow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-follow-api-openapi.yml
- filename: 3gppscout-com-images-api-openapi.yml
  format: yaml
  label: 3GPP Scout Images API
  slug: 3gppscout-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-images-api-openapi.yml
- filename: 3gppscout-com-meetings-api-openapi.yml
  format: yaml
  label: 3GPP Scout Meetings API
  slug: 3gppscout-com-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-meetings-api-openapi.yml
- filename: 3gppscout-com-news-api-openapi.yml
  format: yaml
  label: 3GPP Scout News API
  slug: 3gppscout-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-news-api-openapi.yml
- filename: 3gppscout-com-organizations-api-openapi.yml
  format: yaml
  label: 3GPP Scout Organizations API
  slug: 3gppscout-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-organizations-api-openapi.yml
- filename: 3gppscout-com-positions-api-openapi.yml
  format: yaml
  label: 3GPP Scout Positions API
  slug: 3gppscout-com-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-positions-api-openapi.yml
- filename: 3gppscout-com-rfcs-api-openapi.yml
  format: yaml
  label: 3GPP Scout Rfcs API
  slug: 3gppscout-com-rfcs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-rfcs-api-openapi.yml
- filename: 3gppscout-com-search-api-openapi.yml
  format: yaml
  label: 3GPP Scout Search API
  slug: 3gppscout-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-search-api-openapi.yml
- filename: 3gppscout-com-sections-api-openapi.yml
  format: yaml
  label: 3GPP Scout Sections API
  slug: 3gppscout-com-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-sections-api-openapi.yml
- filename: 3gppscout-com-system-api-openapi.yml
  format: yaml
  label: 3GPP Scout System API
  slug: 3gppscout-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-system-api-openapi.yml
- filename: 3gppscout-com-tdocs-api-openapi.yml
  format: yaml
  label: 3GPP Scout Tdocs API
  slug: 3gppscout-com-tdocs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-tdocs-api-openapi.yml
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
  domain: 3gppscout.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 24 09:53:08 2027 GMT
  host: 3gppscout.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 20 23:44:51 2027 GMT
  host: api.3gppscout.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 3GPP Scout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 3GPP Scout, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 3GPP Scout
provider_slug: 3gppscout-com
slug: 3gppscout-com-domain-security
source_filename: 3gppscout-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 3gppscout.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 09:53:08 2027 GMT\n  hsts: false\n- host: api.3gppscout.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 23:44:51 2027 GMT\n  hsts: null\ndomains:\n- domain: 3gppscout.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/3gppscout-com/security/3gppscout-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- 3GPP
- Standards
- Search
- Artificial Intelligence
---
