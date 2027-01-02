---
api_specs:
- filename: fullstory-sessions-api-openapi.yml
  format: yaml
  label: FullStory Sessions API
  slug: fullstory-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullstory/openapi/fullstory-sessions-api-openapi.yml
- filename: fullstory-batch-import-api-openapi.yml
  format: yaml
  label: FullStory Batch Import API
  slug: fullstory-batch-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullstory/openapi/fullstory-batch-import-api-openapi.yml
- filename: fullstory-endpoints-api-openapi.yml
  format: yaml
  label: FullStory Endpoints API
  slug: fullstory-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullstory/openapi/fullstory-endpoints-api-openapi.yml
- filename: fullstory-event-types-api-openapi.yml
  format: yaml
  label: FullStory Event Types API
  slug: fullstory-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullstory/openapi/fullstory-event-types-api-openapi.yml
- filename: fullstory-events-api-openapi.yml
  format: yaml
  label: FullStory Events API
  slug: fullstory-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullstory/openapi/fullstory-events-api-openapi.yml
- filename: fullstory-exports-api-openapi.yml
  format: yaml
  label: FullStory Exports API
  slug: fullstory-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullstory/openapi/fullstory-exports-api-openapi.yml
- filename: fullstory-operations-api-openapi.yml
  format: yaml
  label: FullStory Operations API
  slug: fullstory-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullstory/openapi/fullstory-operations-api-openapi.yml
- filename: fullstory-segments-api-openapi.yml
  format: yaml
  label: FullStory Segments API
  slug: fullstory-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullstory/openapi/fullstory-segments-api-openapi.yml
- filename: fullstory-session-events-api-openapi.yml
  format: yaml
  label: FullStory Session Events API
  slug: fullstory-session-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullstory/openapi/fullstory-session-events-api-openapi.yml
- filename: fullstory-session-summaries-api-openapi.yml
  format: yaml
  label: FullStory Session Summaries API
  slug: fullstory-session-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullstory/openapi/fullstory-session-summaries-api-openapi.yml
- filename: fullstory-users-api-openapi.yml
  format: yaml
  label: FullStory Users API
  slug: fullstory-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullstory/openapi/fullstory-users-api-openapi.yml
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
  domain: fullstory.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - stripe
hosts:
- cert_expires: Feb 18 16:57:29 2027 GMT
  host: www.fullstory.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 08:45:48 2027 GMT
  host: developer.fullstory.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 10:28:07 2027 GMT
  host: api.fullstory.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FullStory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FullStory, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FullStory
provider_slug: fullstory
slug: fullstory-domain-security
source_filename: fullstory-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fullstory.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 16:57:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.fullstory.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 08:45:48 2027 GMT\n  hsts: false\n- host: api.fullstory.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 10:28:07 2027 GMT\n  hsts: null\ndomains:\n- domain: fullstory.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fullstory/security/fullstory-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Session Replay
- Product Analytics
- Digital Experience
- Behavioral Analytics
- Frontend Monitoring
---
