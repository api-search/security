---
api_specs:
- filename: work-market-assignments-api-openapi.yml
  format: yaml
  label: Work Market Assignments API
  slug: work-market-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/work-market/openapi/work-market-assignments-api-openapi.yml
- filename: work-market-authorization-api-openapi.yml
  format: yaml
  label: Work Market Authorization API
  slug: work-market-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/work-market/openapi/work-market-authorization-api-openapi.yml
- filename: work-market-constants-api-openapi.yml
  format: yaml
  label: Work Market Constants API
  slug: work-market-constants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/work-market/openapi/work-market-constants-api-openapi.yml
- filename: work-market-custom-fields-api-openapi.yml
  format: yaml
  label: Work Market Custom Fields API
  slug: work-market-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/work-market/openapi/work-market-custom-fields-api-openapi.yml
- filename: work-market-labels-api-openapi.yml
  format: yaml
  label: Work Market Labels API
  slug: work-market-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/work-market/openapi/work-market-labels-api-openapi.yml
- filename: work-market-locations-api-openapi.yml
  format: yaml
  label: Work Market Locations API
  slug: work-market-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/work-market/openapi/work-market-locations-api-openapi.yml
- filename: work-market-projects-api-openapi.yml
  format: yaml
  label: Work Market Projects API
  slug: work-market-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/work-market/openapi/work-market-projects-api-openapi.yml
- filename: work-market-talent-pools-api-openapi.yml
  format: yaml
  label: Work Market Talent Pools API
  slug: work-market-talent-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/work-market/openapi/work-market-talent-pools-api-openapi.yml
- filename: work-market-updatecheckin-api-openapi.yml
  format: yaml
  label: Work Market UpdateCheckIn API
  slug: work-market-updatecheckin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/work-market/openapi/work-market-updatecheckin-api-openapi.yml
- filename: work-market-address-book-api-openapi.yml
  format: yaml
  label: Work Market Address Book API
  slug: work-market-address-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/work-market/openapi/work-market-address-book-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "comodoca.com"
  - 0 issuewild "digicert.com"
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workmarket.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
hosts:
- cert_expires: May 30 23:59:59 2027 GMT
  host: workmarket.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 00:02:16 2027 GMT
  host: employer-api.workmarket.com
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
- cert_expires: May 30 23:59:59 2027 GMT
  host: www.workmarket.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Work Market Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Work Market, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Work Market
provider_slug: work-market
slug: work-market-domain-security
source_filename: work-market-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: workmarket.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: employer-api.workmarket.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 00:02:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.workmarket.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: workmarket.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/work-market/security/work-market-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Workforce Management
- Contractors
- Freelance
- Gig Economy
- Human Resources
- Payments
- Field Service Management
- Staffing
---
