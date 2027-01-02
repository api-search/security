---
api_specs:
- filename: applike-app-partner-connection-api-openapi.yml
  format: yaml
  label: AppLike Group App Partner Connection API
  slug: applike-app-partner-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applike/openapi/applike-app-partner-connection-api-openapi.yml
- filename: applike-apps-api-openapi.yml
  format: yaml
  label: AppLike Group Apps API
  slug: applike-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applike/openapi/applike-apps-api-openapi.yml
- filename: applike-bids-api-openapi.yml
  format: yaml
  label: AppLike Group Bids API
  slug: applike-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applike/openapi/applike-bids-api-openapi.yml
- filename: applike-campaigns-api-openapi.yml
  format: yaml
  label: AppLike Group Campaigns API
  slug: applike-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applike/openapi/applike-campaigns-api-openapi.yml
- filename: applike-partner-configurations-api-openapi.yml
  format: yaml
  label: AppLike Group Partner Configurations API
  slug: applike-partner-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applike/openapi/applike-partner-configurations-api-openapi.yml
- filename: applike-partners-api-openapi.yml
  format: yaml
  label: AppLike Group Partners API
  slug: applike-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applike/openapi/applike-partners-api-openapi.yml
- filename: applike-app-events-api-openapi.yml
  format: yaml
  label: AppLike Group App Events API
  slug: applike-app-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applike/openapi/applike-app-events-api-openapi.yml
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
  domain: applike-group.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: justtrack.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
hosts:
- cert_expires: Feb 27 22:58:13 2027 GMT
  host: applike-group.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 29 16:20:00 2027 GMT
  host: docs.justtrack.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: api.justtrack.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AppLike Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AppLike Group, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AppLike Group
provider_slug: applike
slug: applike-domain-security
source_filename: applike-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: applike-group.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 22:58:13 2027 GMT\n  hsts: false\n- host: docs.justtrack.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 16:20:00 2027 GMT\n  hsts: false\n- host: api.justtrack.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: applike-group.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n- domain: justtrack.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/applike/security/applike-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Mobile Attribution
- User Acquisition
- AdTech
- Mobile Advertising
- App Monetization
- Rewarded Advertising
- Mobile SDK
- Mobile Analytics
- Marketing Attribution
- Mobile Games
- Event Tracking
- Company
---
