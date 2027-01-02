---
api_specs:
- filename: gls-group-authentication-api-openapi.yml
  format: yaml
  label: GLS Group Authentication API
  slug: gls-group-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-authentication-api-openapi.yml
- filename: gls-group-delivery-api-openapi.yml
  format: yaml
  label: GLS Group Delivery API
  slug: gls-group-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-delivery-api-openapi.yml
- filename: gls-group-deliveryoptions-api-openapi.yml
  format: yaml
  label: GLS Group Delivery Options API
  slug: gls-group-deliveryoptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-deliveryoptions-api-openapi.yml
- filename: gls-group-home-api-openapi.yml
  format: yaml
  label: GLS Group Home API
  slug: gls-group-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-home-api-openapi.yml
- filename: gls-group-monitor-api-openapi.yml
  format: yaml
  label: GLS Group Monitor API
  slug: gls-group-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-monitor-api-openapi.yml
- filename: gls-group-parcel-api-openapi.yml
  format: yaml
  label: GLS Group Parcel API
  slug: gls-group-parcel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-parcel-api-openapi.yml
- filename: gls-group-parcelshop-api-openapi.yml
  format: yaml
  label: GLS Group Parcel Shop API
  slug: gls-group-parcelshop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-parcelshop-api-openapi.yml
- filename: gls-group-pickup-api-openapi.yml
  format: yaml
  label: GLS Group Pickup API
  slug: gls-group-pickup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-pickup-api-openapi.yml
- filename: gls-group-pod-api-openapi.yml
  format: yaml
  label: GLS Group Pod API
  slug: gls-group-pod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-pod-api-openapi.yml
- filename: gls-group-shopreturn-api-openapi.yml
  format: yaml
  label: GLS Group Shop Return API
  slug: gls-group-shopreturn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-shopreturn-api-openapi.yml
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
  domain: gls-group.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - miro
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
  domain: gls-group.eu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - cisco
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: gls-group.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May 26 11:10:07 2027 GMT
  host: shipit.gls-group.eu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: api-portal.gls.nl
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
name: GLS Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GLS Group, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GLS Group
provider_slug: gls-group
slug: gls-group-domain-security
source_filename: gls-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gls-group.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: shipit.gls-group.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 26 11:10:07 2027 GMT\n  hsts: false\n- host: api-portal.gls.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gls-group.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gls-group.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gls-group/security/gls-group-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Logistics
- Supply Chain
- Netherlands
- Parcel
- Shipping
- Track and Trace
- Freight
- Last Mile Delivery
- Europe
- Customs
---
