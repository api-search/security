---
api_specs:
- filename: zaius-compliance-api-openapi.yml
  format: yaml
  label: Zaius Compliance API
  slug: zaius-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-compliance-api-openapi.yml
- filename: zaius-consent-api-openapi.yml
  format: yaml
  label: Zaius Consent API
  slug: zaius-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-consent-api-openapi.yml
- filename: zaius-consent-legacy-api-openapi.yml
  format: yaml
  label: Zaius Consent (Legacy) API
  slug: zaius-consent-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-consent-legacy-api-openapi.yml
- filename: zaius-customers-api-openapi.yml
  format: yaml
  label: Zaius Customers API
  slug: zaius-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-customers-api-openapi.yml
- filename: zaius-events-api-openapi.yml
  format: yaml
  label: Zaius Events API
  slug: zaius-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-events-api-openapi.yml
- filename: zaius-exports-api-openapi.yml
  format: yaml
  label: Zaius Exports API
  slug: zaius-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-exports-api-openapi.yml
- filename: zaius-fields-schema-api-openapi.yml
  format: yaml
  label: Zaius Fields schema API
  slug: zaius-fields-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-fields-schema-api-openapi.yml
- filename: zaius-identifiers-api-openapi.yml
  format: yaml
  label: Zaius Identifiers API
  slug: zaius-identifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-identifiers-api-openapi.yml
- filename: zaius-lists-api-openapi.yml
  format: yaml
  label: Zaius Lists API
  slug: zaius-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-lists-api-openapi.yml
- filename: zaius-object-schema-api-openapi.yml
  format: yaml
  label: Zaius Object schema API
  slug: zaius-object-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-object-schema-api-openapi.yml
- filename: zaius-objects-api-openapi.yml
  format: yaml
  label: Zaius Objects API
  slug: zaius-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-objects-api-openapi.yml
- filename: zaius-products-api-openapi.yml
  format: yaml
  label: Zaius Products API
  slug: zaius-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-products-api-openapi.yml
- filename: zaius-reachability-api-openapi.yml
  format: yaml
  label: Zaius Reachability API
  slug: zaius-reachability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-reachability-api-openapi.yml
- filename: zaius-realtimesegments-api-openapi.yml
  format: yaml
  label: Zaius RealtimeSegments API
  slug: zaius-realtimesegments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-realtimesegments-api-openapi.yml
- filename: zaius-recommendations-api-openapi.yml
  format: yaml
  label: Zaius Recommendations API
  slug: zaius-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-recommendations-api-openapi.yml
- filename: zaius-relationships-schema-api-openapi.yml
  format: yaml
  label: Zaius Relationships schema API
  slug: zaius-relationships-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaius/openapi/zaius-relationships-schema-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: optimizely.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - docusign
  - dropbox
  - facebook
  - google
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Jan 22 20:45:31 2027 GMT
  host: www.optimizely.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 31 13:36:58 2026 GMT
  host: docs.developers.optimizely.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 18 14:47:43 2027 GMT
  host: api.us1.odp.optimizely.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zaius Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zaius, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Zaius
provider_slug: zaius
slug: zaius-domain-security
source_filename: zaius-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.optimizely.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 20:45:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.developers.optimizely.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 13:36:58 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.us1.odp.optimizely.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 18 14:47:43 2027 GMT\n  hsts: null\ndomains:\n- domain: optimizely.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zaius/security/zaius-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Customer Data Platform
- CDP
- Marketing
- Personalization
- Segmentation
- E-Commerce
- Customer Data
- Real-Time Audiences
- Event
---
