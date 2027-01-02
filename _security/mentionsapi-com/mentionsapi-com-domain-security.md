---
api_specs:
- filename: mentionsapi-com-ask-api-openapi.yml
  format: yaml
  label: MentionsAPI Ask API
  slug: mentionsapi-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-ask-api-openapi.yml
- filename: mentionsapi-com-billing-api-openapi.yml
  format: yaml
  label: MentionsAPI Billing API
  slug: mentionsapi-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-billing-api-openapi.yml
- filename: mentionsapi-com-check-api-openapi.yml
  format: yaml
  label: MentionsAPI Check API
  slug: mentionsapi-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-check-api-openapi.yml
- filename: mentionsapi-com-compare-api-openapi.yml
  format: yaml
  label: MentionsAPI Compare API
  slug: mentionsapi-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-compare-api-openapi.yml
- filename: mentionsapi-com-discover-api-openapi.yml
  format: yaml
  label: MentionsAPI Discover API
  slug: mentionsapi-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-discover-api-openapi.yml
- filename: mentionsapi-com-extract-brands-api-openapi.yml
  format: yaml
  label: MentionsAPI Extract Brands API
  slug: mentionsapi-com-extract-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-extract-brands-api-openapi.yml
- filename: mentionsapi-com-health-api-openapi.yml
  format: yaml
  label: MentionsAPI Health API
  slug: mentionsapi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-health-api-openapi.yml
- filename: mentionsapi-com-keys-api-openapi.yml
  format: yaml
  label: MentionsAPI Keys API
  slug: mentionsapi-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-keys-api-openapi.yml
- filename: mentionsapi-com-mentions-api-openapi.yml
  format: yaml
  label: MentionsAPI Mentions API
  slug: mentionsapi-com-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-mentions-api-openapi.yml
- filename: mentionsapi-com-monitors-api-openapi.yml
  format: yaml
  label: MentionsAPI Monitors API
  slug: mentionsapi-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-monitors-api-openapi.yml
- filename: mentionsapi-com-usage-api-openapi.yml
  format: yaml
  label: MentionsAPI Usage API
  slug: mentionsapi-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-usage-api-openapi.yml
- filename: mentionsapi-com-watch-api-openapi.yml
  format: yaml
  label: MentionsAPI Watch API
  slug: mentionsapi-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-watch-api-openapi.yml
- filename: mentionsapi-com-webhooks-api-openapi.yml
  format: yaml
  label: MentionsAPI Webhooks API
  slug: mentionsapi-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mentionsapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 08:27:01 2027 GMT
  host: mentionsapi.com
  hsts: false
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
- cert_expires: Feb 14 07:33:02 2027 GMT
  host: api.mentionsapi.com
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MentionsAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MentionsAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MentionsAPI
provider_slug: mentionsapi-com
slug: mentionsapi-com-domain-security
source_filename: mentionsapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mentionsapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:27:01 2027 GMT\n  hsts: false\n- host: api.mentionsapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:33:02 2027 GMT\n  hsts: false\ndomains:\n- domain: mentionsapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mentionsapi-com/security/mentionsapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Brand Monitoring
- Search Visibility
- Developer Tools
---
