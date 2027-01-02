---
api_specs:
- filename: placestack-com-account-api-openapi.yml
  format: yaml
  label: placestack-com Account API
  slug: placestack-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-account-api-openapi.yml
- filename: placestack-com-case-api-openapi.yml
  format: yaml
  label: placestack-com Case API
  slug: placestack-com-case-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-case-api-openapi.yml
- filename: placestack-com-event-api-openapi.yml
  format: yaml
  label: placestack-com Event API
  slug: placestack-com-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-event-api-openapi.yml
- filename: placestack-com-jurisdiction-api-openapi.yml
  format: yaml
  label: placestack-com Jurisdiction API
  slug: placestack-com-jurisdiction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-jurisdiction-api-openapi.yml
- filename: placestack-com-list-api-openapi.yml
  format: yaml
  label: placestack-com List API
  slug: placestack-com-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-list-api-openapi.yml
- filename: placestack-com-monitor-api-openapi.yml
  format: yaml
  label: placestack-com Monitor API
  slug: placestack-com-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-monitor-api-openapi.yml
- filename: placestack-com-parcel-api-openapi.yml
  format: yaml
  label: placestack-com Parcel API
  slug: placestack-com-parcel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-parcel-api-openapi.yml
- filename: placestack-com-permit-api-openapi.yml
  format: yaml
  label: placestack-com Permit API
  slug: placestack-com-permit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-permit-api-openapi.yml
- filename: placestack-com-suggestion-api-openapi.yml
  format: yaml
  label: placestack-com Suggestion API
  slug: placestack-com-suggestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-suggestion-api-openapi.yml
- filename: placestack-com-usage-api-openapi.yml
  format: yaml
  label: placestack-com Usage API
  slug: placestack-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-usage-api-openapi.yml
- filename: placestack-com-webhook-api-openapi.yml
  format: yaml
  label: placestack-com Webhook API
  slug: placestack-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-webhook-api-openapi.yml
- filename: placestack-com-zoning-api-openapi.yml
  format: yaml
  label: placestack-com Zoning API
  slug: placestack-com-zoning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-zoning-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: placestack.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 00:18:49 2027 GMT
  host: placestack.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 00:18:49 2027 GMT
  host: api.placestack.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: placestack-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for placestack-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: placestack-com
provider_slug: placestack-com
slug: placestack-com-domain-security
source_filename: placestack-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: placestack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 00:18:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.placestack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 00:18:49 2027 GMT\n  hsts: null\ndomains:\n- domain: placestack.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/placestack-com/security/placestack-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Real Estate
- Data
- Geospatial
- Property
---
