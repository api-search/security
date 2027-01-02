---
api_specs:
- filename: upkeep-assets-api-openapi.yml
  format: yaml
  label: UpKeep Assets API
  slug: upkeep-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upkeep/openapi/upkeep-assets-api-openapi.yml
- filename: upkeep-authentication-api-openapi.yml
  format: yaml
  label: UpKeep Authentication API
  slug: upkeep-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upkeep/openapi/upkeep-authentication-api-openapi.yml
- filename: upkeep-locations-api-openapi.yml
  format: yaml
  label: UpKeep Locations API
  slug: upkeep-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upkeep/openapi/upkeep-locations-api-openapi.yml
- filename: upkeep-meters-api-openapi.yml
  format: yaml
  label: UpKeep Meters API
  slug: upkeep-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upkeep/openapi/upkeep-meters-api-openapi.yml
- filename: upkeep-parts-api-openapi.yml
  format: yaml
  label: UpKeep Parts API
  slug: upkeep-parts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upkeep/openapi/upkeep-parts-api-openapi.yml
- filename: upkeep-preventive-maintenance-api-openapi.yml
  format: yaml
  label: UpKeep Preventive Maintenance API
  slug: upkeep-preventive-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upkeep/openapi/upkeep-preventive-maintenance-api-openapi.yml
- filename: upkeep-purchase-orders-api-openapi.yml
  format: yaml
  label: UpKeep Purchase Orders API
  slug: upkeep-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upkeep/openapi/upkeep-purchase-orders-api-openapi.yml
- filename: upkeep-requests-api-openapi.yml
  format: yaml
  label: UpKeep Requests API
  slug: upkeep-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upkeep/openapi/upkeep-requests-api-openapi.yml
- filename: upkeep-webhooks-api-openapi.yml
  format: yaml
  label: UpKeep Webhooks API
  slug: upkeep-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upkeep/openapi/upkeep-webhooks-api-openapi.yml
- filename: upkeep-work-orders-api-openapi.yml
  format: yaml
  label: UpKeep Work Orders API
  slug: upkeep-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upkeep/openapi/upkeep-work-orders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: upkeep.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: onupkeep.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 13 20:16:35 2027 GMT
  host: upkeep.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 12 23:59:59 2027 GMT
  host: developers.onupkeep.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 05:40:28 2027 GMT
  host: api.onupkeep.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UpKeep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UpKeep, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: UpKeep
provider_slug: upkeep
slug: upkeep-domain-security
source_filename: upkeep-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upkeep.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:16:35 2027 GMT\n  hsts: false\n- host: developers.onupkeep.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: false\n- host: api.onupkeep.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:40:28 2027 GMT\n  hsts: null\ndomains:\n- domain: upkeep.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n\
  \  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: onupkeep.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upkeep/security/upkeep-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- CMMS
- Maintenance Management
- Asset Management
- Facility Management
- Work Orders
---
