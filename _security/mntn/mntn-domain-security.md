---
api_specs:
- filename: mntn-reporting-api-openapi.yml
  format: yaml
  label: MNTN Reporting API 3.0
  slug: mntn-reporting-api-30
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-reporting-api-openapi.yml
- filename: mntn-advertisers-api-openapi.yml
  format: yaml
  label: MNTN Advertisers API
  slug: mntn-advertisers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-advertisers-api-openapi.yml
- filename: mntn-attribution-api-openapi.yml
  format: yaml
  label: MNTN Attribution API
  slug: mntn-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-attribution-api-openapi.yml
- filename: mntn-audiences-api-openapi.yml
  format: yaml
  label: MNTN Audiences API
  slug: mntn-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-audiences-api-openapi.yml
- filename: mntn-batch-api-openapi.yml
  format: yaml
  label: MNTN Batch API
  slug: mntn-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-batch-api-openapi.yml
- filename: mntn-campaigns-api-openapi.yml
  format: yaml
  label: MNTN Campaigns API
  slug: mntn-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-campaigns-api-openapi.yml
- filename: mntn-creatives-api-openapi.yml
  format: yaml
  label: MNTN Creatives API
  slug: mntn-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-creatives-api-openapi.yml
- filename: mntn-flights-api-openapi.yml
  format: yaml
  label: MNTN Flights API
  slug: mntn-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-flights-api-openapi.yml
- filename: mntn-organizations-api-openapi.yml
  format: yaml
  label: MNTN Organizations API
  slug: mntn-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-organizations-api-openapi.yml
- filename: mntn-pixel-api-openapi.yml
  format: yaml
  label: MNTN Pixel API
  slug: mntn-pixel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-pixel-api-openapi.yml
- filename: mntn-pmp-campaign-deals-api-openapi.yml
  format: yaml
  label: MNTN Pmp Campaign Deals API
  slug: mntn-pmp-campaign-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-pmp-campaign-deals-api-openapi.yml
- filename: mntn-pmp-channels-api-openapi.yml
  format: yaml
  label: MNTN Pmp Channels API
  slug: mntn-pmp-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-pmp-channels-api-openapi.yml
- filename: mntn-pmp-deal-groups-api-openapi.yml
  format: yaml
  label: MNTN Pmp Deal Groups API
  slug: mntn-pmp-deal-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-pmp-deal-groups-api-openapi.yml
- filename: mntn-pmp-deals-api-openapi.yml
  format: yaml
  label: MNTN Pmp Deals API
  slug: mntn-pmp-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-pmp-deals-api-openapi.yml
- filename: mntn-pmp-partners-api-openapi.yml
  format: yaml
  label: MNTN Pmp Partners API
  slug: mntn-pmp-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-pmp-partners-api-openapi.yml
- filename: mntn-reference-api-openapi.yml
  format: yaml
  label: MNTN Reference API
  slug: mntn-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-reference-api-openapi.yml
- filename: mntn-apidata-api-openapi.yml
  format: yaml
  label: MNTN Apidata API
  slug: mntn-apidata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-apidata-api-openapi.yml
- filename: mntn-apilist-api-openapi.yml
  format: yaml
  label: MNTN Apilist API
  slug: mntn-apilist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mntn/openapi/mntn-apilist-api-openapi.yml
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
  domain: mountain.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - miro
  - notion
  - openai
  - stripe
  - twilio
hosts:
- cert_expires: Feb 28 20:45:42 2027 GMT
  host: mountain.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 19:26:01 2027 GMT
  host: api3.mountain.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 11:43:36 2027 GMT
  host: api.mountain.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MNTN Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MNTN, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MNTN
provider_slug: mntn
slug: mntn-domain-security
source_filename: mntn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mountain.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 20:45:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api3.mountain.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 19:26:01 2027 GMT\n  hsts: null\n- host: api.mountain.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 11:43:36 2027 GMT\n  hsts: null\ndomains:\n- domain: mountain.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - miro\n  - notion\n  - openai\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mntn/security/mntn-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Connected TV
- Ctv Advertising
- Advertising
- Performance Marketing
- Streaming TV
- Media Buying
- Attribution
- Audience Targeting
- Conversion Tracking
- Programmatic Advertising
- Private-Marketplace
- Marketing Reporting
- AdTech
---
