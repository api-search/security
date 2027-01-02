---
api_specs:
- filename: amagi-add-user-api-openapi.yml
  format: yaml
  label: Amagi Add User API
  slug: amagi-add-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-add-user-api-openapi.yml
- filename: amagi-cancel-api-openapi.yml
  format: yaml
  label: Amagi Cancel API
  slug: amagi-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-cancel-api-openapi.yml
- filename: amagi-create-customer-api-openapi.yml
  format: yaml
  label: Amagi Create Customer API
  slug: amagi-create-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-create-customer-api-openapi.yml
- filename: amagi-delete-customer-api-openapi.yml
  format: yaml
  label: Amagi Delete Customer API
  slug: amagi-delete-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-delete-customer-api-openapi.yml
- filename: amagi-destroy-api-openapi.yml
  format: yaml
  label: Amagi Destroy API
  slug: amagi-destroy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-destroy-api-openapi.yml
- filename: amagi-disable-user-api-openapi.yml
  format: yaml
  label: Amagi Disable User API
  slug: amagi-disable-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-disable-user-api-openapi.yml
- filename: amagi-enable-user-api-openapi.yml
  format: yaml
  label: Amagi Enable User API
  slug: amagi-enable-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-enable-user-api-openapi.yml
- filename: amagi-get-info-api-openapi.yml
  format: yaml
  label: Amagi Get Info API
  slug: amagi-get-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-get-info-api-openapi.yml
- filename: amagi-get-key-api-openapi.yml
  format: yaml
  label: Amagi Get Key API
  slug: amagi-get-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-get-key-api-openapi.yml
- filename: amagi-get-metrics-api-openapi.yml
  format: yaml
  label: Amagi Get Metrics API
  slug: amagi-get-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-get-metrics-api-openapi.yml
- filename: amagi-head-key-api-openapi.yml
  format: yaml
  label: Amagi Head Key API
  slug: amagi-head-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-head-key-api-openapi.yml
- filename: amagi-list-api-openapi.yml
  format: yaml
  label: Amagi List API
  slug: amagi-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-list-api-openapi.yml
- filename: amagi-list-keys-api-openapi.yml
  format: yaml
  label: Amagi List Keys API
  slug: amagi-list-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-list-keys-api-openapi.yml
- filename: amagi-list-versions-api-openapi.yml
  format: yaml
  label: Amagi List Versions API
  slug: amagi-list-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-list-versions-api-openapi.yml
- filename: amagi-logs-api-openapi.yml
  format: yaml
  label: Amagi Logs API
  slug: amagi-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-logs-api-openapi.yml
- filename: amagi-regenerate-token-api-openapi.yml
  format: yaml
  label: Amagi Regenerate Token API
  slug: amagi-regenerate-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-regenerate-token-api-openapi.yml
- filename: amagi-retry-api-openapi.yml
  format: yaml
  label: Amagi Retry API
  slug: amagi-retry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-retry-api-openapi.yml
- filename: amagi-set-key-api-openapi.yml
  format: yaml
  label: Amagi Set Key API
  slug: amagi-set-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-set-key-api-openapi.yml
- filename: amagi-status-api-openapi.yml
  format: yaml
  label: Amagi Status API
  slug: amagi-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-status-api-openapi.yml
- filename: amagi-submit-api-openapi.yml
  format: yaml
  label: Amagi Submit API
  slug: amagi-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amagi/openapi/amagi-submit-api-openapi.yml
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
  domain: amagi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - miro
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amagi.tv
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
hosts:
- cert_expires: Jan 23 09:46:25 2027 GMT
  host: www.amagi.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: May 18 23:59:59 2027 GMT
  host: mapsor.amagi.tv
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 00:44:56 2027 GMT
  host: api.mapsor.amagi.tv
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Amagi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amagi, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amagi
provider_slug: amagi
slug: amagi-domain-security
source_filename: amagi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.amagi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 09:46:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mapsor.amagi.tv\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 23:59:59 2027 GMT\n  hsts: false\n- host: api.mapsor.amagi.tv\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 00:44:56 2027 GMT\n  hsts: null\ndomains:\n- domain: amagi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amagi.tv\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amagi/security/amagi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Media
- Broadcast
- Streaming
- Video
- CTV
- FAST
- Advertising
- Cloud
- Playout
---
