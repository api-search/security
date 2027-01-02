---
api_specs:
- filename: preqin-active-user-subscription-info-api-openapi.yml
  format: yaml
  label: Preqin Active User Subscription Info API
  slug: preqin-active-user-subscription-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-active-user-subscription-info-api-openapi.yml
- filename: preqin-connect-api-openapi.yml
  format: yaml
  label: Preqin Connect API
  slug: preqin-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-connect-api-openapi.yml
- filename: preqin-deal-api-openapi.yml
  format: yaml
  label: Preqin Deal API
  slug: preqin-deal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-deal-api-openapi.yml
- filename: preqin-fund-api-openapi.yml
  format: yaml
  label: Preqin Fund API
  slug: preqin-fund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-fund-api-openapi.yml
- filename: preqin-fund-manager-api-openapi.yml
  format: yaml
  label: Preqin Fund Manager API
  slug: preqin-fund-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-fund-manager-api-openapi.yml
- filename: preqin-fund-performance-api-openapi.yml
  format: yaml
  label: Preqin Fund Performance API
  slug: preqin-fund-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-fund-performance-api-openapi.yml
- filename: preqin-investment-consultant-api-openapi.yml
  format: yaml
  label: Preqin Investment Consultant API
  slug: preqin-investment-consultant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-investment-consultant-api-openapi.yml
- filename: preqin-investor-api-openapi.yml
  format: yaml
  label: Preqin Investor API
  slug: preqin-investor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-investor-api-openapi.yml
- filename: preqin-investor-commitment-add-on-api-openapi.yml
  format: yaml
  label: Preqin Investor Commitment (Add-on) API
  slug: preqin-investor-commitment-add-on-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-investor-commitment-add-on-api-openapi.yml
- filename: preqin-news-api-openapi.yml
  format: yaml
  label: Preqin News API
  slug: preqin-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-news-api-openapi.yml
- filename: preqin-service-provider-api-openapi.yml
  format: yaml
  label: Preqin Service Provider API
  slug: preqin-service-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-service-provider-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:infosec@preqin.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: preqin.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - cisco
  - google
hosts:
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: www.preqin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: developer.preqin.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: api.preqin.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Preqin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Preqin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Preqin
provider_slug: preqin
slug: preqin-domain-security
source_filename: preqin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.preqin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.preqin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: false\n- host: api.preqin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: preqin.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:infosec@preqin.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - cisco\n  - google\n  mx:\
  \ 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/preqin/security/preqin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Alternative Assets
- Data
- Analytics
- Private Markets
- Research
---
