---
api_specs:
- filename: ribbon-health-cost-estimates-api-openapi.yml
  format: yaml
  label: Ribbon Health Cost Estimates API
  slug: ribbon-health-cost-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-health/openapi/ribbon-health-cost-estimates-api-openapi.yml
- filename: ribbon-health-filters-api-openapi.yml
  format: yaml
  label: Ribbon Health Filters API
  slug: ribbon-health-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-health/openapi/ribbon-health-filters-api-openapi.yml
- filename: ribbon-health-focus-area-endpoints-api-openapi.yml
  format: yaml
  label: Ribbon Health Focus Area Endpoints API
  slug: ribbon-health-focus-area-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-health/openapi/ribbon-health-focus-area-endpoints-api-openapi.yml
- filename: ribbon-health-locations-api-openapi.yml
  format: yaml
  label: Ribbon Health Locations API
  slug: ribbon-health-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-health/openapi/ribbon-health-locations-api-openapi.yml
- filename: ribbon-health-networks-api-openapi.yml
  format: yaml
  label: Ribbon Health Networks API
  slug: ribbon-health-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-health/openapi/ribbon-health-networks-api-openapi.yml
- filename: ribbon-health-organizations-api-openapi.yml
  format: yaml
  label: Ribbon Health Organizations API
  slug: ribbon-health-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-health/openapi/ribbon-health-organizations-api-openapi.yml
- filename: ribbon-health-price-transparency-api-openapi.yml
  format: yaml
  label: Ribbon Health Price Transparency API
  slug: ribbon-health-price-transparency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-health/openapi/ribbon-health-price-transparency-api-openapi.yml
- filename: ribbon-health-providers-api-openapi.yml
  format: yaml
  label: Ribbon Health Providers API
  slug: ribbon-health-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-health/openapi/ribbon-health-providers-api-openapi.yml
- filename: ribbon-health-reference-endpoints-api-openapi.yml
  format: yaml
  label: Ribbon Health Reference Endpoints API
  slug: ribbon-health-reference-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-health/openapi/ribbon-health-reference-endpoints-api-openapi.yml
- filename: ribbon-health-tins-api-openapi.yml
  format: yaml
  label: Ribbon Health TINs API
  slug: ribbon-health-tins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-health/openapi/ribbon-health-tins-api-openapi.yml
- filename: ribbon-health-price-transparency-v2-api-openapi.yml
  format: yaml
  label: Ribbon Health Price Transparency v2 API
  slug: ribbon-health-price-transparency-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-health/openapi/ribbon-health-price-transparency-v2-api-openapi.yml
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
  domain: h1.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 15 16:45:23 2027 GMT
  host: h1.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: ribbon.readme.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: api.ribbonhealth.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ribbon Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ribbon Health, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ribbon Health
provider_slug: ribbon-health
slug: ribbon-health-domain-security
source_filename: ribbon-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: h1.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:45:23 2027 GMT\n  hsts: false\n- host: ribbon.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ribbonhealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: h1.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ribbon-health/security/ribbon-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Provider Directory
- Insurance
- Clinical Data
- Care Navigation
- Eligibility
- Price Transparency
- Provider Search
- Health Plans
- Digital Health
---
