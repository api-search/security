---
api_specs:
- filename: goodlord-agent-api-openapi.yml
  format: yaml
  label: Goodlord Agent API
  slug: goodlord-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-agent-api-openapi.yml
- filename: goodlord-application-api-openapi.yml
  format: yaml
  label: Goodlord Application API
  slug: goodlord-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-application-api-openapi.yml
- filename: goodlord-authentication-api-openapi.yml
  format: yaml
  label: Goodlord Authentication API
  slug: goodlord-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-authentication-api-openapi.yml
- filename: goodlord-company-api-openapi.yml
  format: yaml
  label: Goodlord Company API
  slug: goodlord-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-company-api-openapi.yml
- filename: goodlord-file-api-openapi.yml
  format: yaml
  label: Goodlord File API
  slug: goodlord-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-file-api-openapi.yml
- filename: goodlord-insuranceclaim-api-openapi.yml
  format: yaml
  label: Goodlord Insurance Claim API
  slug: goodlord-insuranceclaim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-insuranceclaim-api-openapi.yml
- filename: goodlord-media-api-openapi.yml
  format: yaml
  label: Goodlord Media API
  slug: goodlord-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-media-api-openapi.yml
- filename: goodlord-payment-api-openapi.yml
  format: yaml
  label: Goodlord Payment API
  slug: goodlord-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-payment-api-openapi.yml
- filename: goodlord-rentschedule-api-openapi.yml
  format: yaml
  label: Goodlord Rent Schedule API
  slug: goodlord-rentschedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-rentschedule-api-openapi.yml
- filename: goodlord-rentschedulerow-api-openapi.yml
  format: yaml
  label: Goodlord Rent Schedule Row API
  slug: goodlord-rentschedulerow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-rentschedulerow-api-openapi.yml
- filename: goodlord-rentschedulerowpostdto-api-openapi.yml
  format: yaml
  label: Goodlord Rent Schedule Row Post Dto API
  slug: goodlord-rentschedulerowpostdto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-rentschedulerowpostdto-api-openapi.yml
- filename: goodlord-rentschedulerowupdate-api-openapi.yml
  format: yaml
  label: Goodlord Rent Schedule Row Update API
  slug: goodlord-rentschedulerowupdate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-rentschedulerowupdate-api-openapi.yml
- filename: goodlord-role-api-openapi.yml
  format: yaml
  label: Goodlord Role API
  slug: goodlord-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-role-api-openapi.yml
- filename: goodlord-rolegroup-api-openapi.yml
  format: yaml
  label: Goodlord Role Group API
  slug: goodlord-rolegroup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-rolegroup-api-openapi.yml
- filename: goodlord-subject-api-openapi.yml
  format: yaml
  label: Goodlord Subject API
  slug: goodlord-subject-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodlord/openapi/goodlord-subject-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: goodlord.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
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
  dnssec: false
  dnssec_validated: false
  domain: goodlord.co
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 22:20:51 2027 GMT
  host: www.goodlord.com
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
- cert_expires: Jan 30 04:50:15 2027 GMT
  host: portal.goodlord.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: insurance-app.goodlord.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Goodlord Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Goodlord, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Goodlord
provider_slug: goodlord
slug: goodlord-domain-security
source_filename: goodlord-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.goodlord.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:20:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: portal.goodlord.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:50:15 2027 GMT\n  hsts: false\n- host: insurance-app.goodlord.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: goodlord.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: goodlord.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/goodlord/security/goodlord-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- United Kingdom
- PropTech
- Property Management
- Rentals
- Lettings
- Tenant Referencing
- Tenancy Management
- Insurance
- Payments
---
