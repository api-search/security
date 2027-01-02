---
api_specs:
- filename: drip-accounts-api-openapi.yml
  format: yaml
  label: Drip Accounts API
  slug: drip-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drip/openapi/drip-accounts-api-openapi.yml
- filename: drip-broadcasts-api-openapi.yml
  format: yaml
  label: Drip Broadcasts API
  slug: drip-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drip/openapi/drip-broadcasts-api-openapi.yml
- filename: drip-campaigns-api-openapi.yml
  format: yaml
  label: Drip Campaigns API
  slug: drip-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drip/openapi/drip-campaigns-api-openapi.yml
- filename: drip-conversions-api-openapi.yml
  format: yaml
  label: Drip Conversions API
  slug: drip-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drip/openapi/drip-conversions-api-openapi.yml
- filename: drip-custom-fields-api-openapi.yml
  format: yaml
  label: Drip Custom Fields API
  slug: drip-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drip/openapi/drip-custom-fields-api-openapi.yml
- filename: drip-events-api-openapi.yml
  format: yaml
  label: Drip Events API
  slug: drip-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drip/openapi/drip-events-api-openapi.yml
- filename: drip-forms-api-openapi.yml
  format: yaml
  label: Drip Forms API
  slug: drip-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drip/openapi/drip-forms-api-openapi.yml
- filename: drip-orders-api-openapi.yml
  format: yaml
  label: Drip Orders API
  slug: drip-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drip/openapi/drip-orders-api-openapi.yml
- filename: drip-shopper-activity-api-openapi.yml
  format: yaml
  label: Drip Shopper Activity API
  slug: drip-shopper-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drip/openapi/drip-shopper-activity-api-openapi.yml
- filename: drip-subscribers-api-openapi.yml
  format: yaml
  label: Drip Subscribers API
  slug: drip-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drip/openapi/drip-subscribers-api-openapi.yml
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
  domain: drip.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getdrip.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 14 07:46:55 2027 GMT
  host: www.drip.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar 17 00:50:18 2027 GMT
  host: developer.drip.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: api.getdrip.com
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
name: Drip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Drip, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Drip
provider_slug: drip
slug: drip-domain-security
source_filename: drip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.drip.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:46:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.drip.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 00:50:18 2027 GMT\n  hsts: false\n- host: api.getdrip.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: drip.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: getdrip.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/drip/security/drip-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Marketing
- Marketing Automation
- E-Commerce
- Customer Engagement
- Campaigns
- Workflows
---
