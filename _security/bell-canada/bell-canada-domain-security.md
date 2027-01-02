---
api_specs:
- filename: bell-canada-cancelserviceorder-api-openapi.yml
  format: yaml
  label: Bell Canada Cancel Service Order API
  slug: bell-canada-cancelserviceorder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bell-canada/openapi/bell-canada-cancelserviceorder-api-openapi.yml
- filename: bell-canada-changerequest-api-openapi.yml
  format: yaml
  label: Bell Canada Change Request API
  slug: bell-canada-changerequest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bell-canada/openapi/bell-canada-changerequest-api-openapi.yml
- filename: bell-canada-events-subscription-api-openapi.yml
  format: yaml
  label: Bell Canada events subscription API
  slug: bell-canada-events-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bell-canada/openapi/bell-canada-events-subscription-api-openapi.yml
- filename: bell-canada-logicalresource-api-openapi.yml
  format: yaml
  label: Bell Canada Logical Resource API
  slug: bell-canada-logicalresource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bell-canada/openapi/bell-canada-logicalresource-api-openapi.yml
- filename: bell-canada-notification-listeners-client-side-api-openapi.yml
  format: yaml
  label: Bell Canada notification listeners (client side) API
  slug: bell-canada-notification-listeners-client-side-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bell-canada/openapi/bell-canada-notification-listeners-client-side-api-openapi.yml
- filename: bell-canada-physicalresource-api-openapi.yml
  format: yaml
  label: Bell Canada Physical Resource API
  slug: bell-canada-physicalresource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bell-canada/openapi/bell-canada-physicalresource-api-openapi.yml
- filename: bell-canada-resource-api-openapi.yml
  format: yaml
  label: Bell Canada Resource API
  slug: bell-canada-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bell-canada/openapi/bell-canada-resource-api-openapi.yml
- filename: bell-canada-service-order-api-openapi.yml
  format: yaml
  label: Bell Canada Service Order API
  slug: bell-canada-service-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bell-canada/openapi/bell-canada-service-order-api-openapi.yml
- filename: bell-canada-trouble-ticket-api-openapi.yml
  format: yaml
  label: Bell Canada Trouble Ticket API
  slug: bell-canada-trouble-ticket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bell-canada/openapi/bell-canada-trouble-ticket-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bell.ca
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: May 19 23:59:59 2027 GMT
  host: www.bell.ca
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: developer.bell.ca
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Bell Canada Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bell Canada, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bell Canada
provider_slug: bell-canada
slug: bell-canada-domain-security
source_filename: bell-canada-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bell.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.bell.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bell.ca\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bell-canada/security/bell-canada-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telecommunications
- Canada
- Mobile Network Operator
- Broadband
- 5G
- IoT
- TM Forum
- BSS
- OSS
- Network APIs
- CAMARA
- Open Gateway
- Identity Verification
- SIM Swap
- Enterprise
---
