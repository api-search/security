---
api_specs:
- filename: confident-lims-client-info-api-openapi.yml
  format: yaml
  label: Confident LIMS Client Info API
  slug: confident-lims-client-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-lims/openapi/confident-lims-client-info-api-openapi.yml
- filename: confident-lims-clients-api-openapi.yml
  format: yaml
  label: Confident LIMS Clients API
  slug: confident-lims-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-lims/openapi/confident-lims-clients-api-openapi.yml
- filename: confident-lims-lab-info-api-openapi.yml
  format: yaml
  label: Confident LIMS Lab Info API
  slug: confident-lims-lab-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-lims/openapi/confident-lims-lab-info-api-openapi.yml
- filename: confident-lims-labs-api-openapi.yml
  format: yaml
  label: Confident LIMS Labs API
  slug: confident-lims-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-lims/openapi/confident-lims-labs-api-openapi.yml
- filename: confident-lims-order-status-api-openapi.yml
  format: yaml
  label: Confident LIMS Order Status API
  slug: confident-lims-order-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-lims/openapi/confident-lims-order-status-api-openapi.yml
- filename: confident-lims-orders-api-openapi.yml
  format: yaml
  label: Confident LIMS Orders API
  slug: confident-lims-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-lims/openapi/confident-lims-orders-api-openapi.yml
- filename: confident-lims-reference-data-api-openapi.yml
  format: yaml
  label: Confident LIMS Reference Data API
  slug: confident-lims-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-lims/openapi/confident-lims-reference-data-api-openapi.yml
- filename: confident-lims-sample-files-api-openapi.yml
  format: yaml
  label: Confident LIMS Sample Files API
  slug: confident-lims-sample-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-lims/openapi/confident-lims-sample-files-api-openapi.yml
- filename: confident-lims-samples-api-openapi.yml
  format: yaml
  label: Confident LIMS Samples API
  slug: confident-lims-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-lims/openapi/confident-lims-samples-api-openapi.yml
- filename: confident-lims-test-results-api-openapi.yml
  format: yaml
  label: Confident LIMS Test Results API
  slug: confident-lims-test-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-lims/openapi/confident-lims-test-results-api-openapi.yml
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
  domain: confidentlims.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 10 00:06:16 2027 GMT
  host: www.confidentlims.com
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
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: confidentlims.readme.io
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
- cert_expires: Jun 18 00:21:22 2027 GMT
  host: api.confidentcannabis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Confident LIMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Confident LIMS, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Confident LIMS
provider_slug: confident-lims
slug: confident-lims-domain-security
source_filename: confident-lims-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.confidentlims.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:06:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: confidentlims.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: null\n- host: api.confidentcannabis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 00:21:22 2027 GMT\n  hsts: null\ndomains:\n- domain: confidentlims.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/confident-lims/security/confident-lims-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- LIMS
- Laboratory Information Management
- Analytical Testing
- Cannabis Testing
- Compliance
- Sample Management
- Lab Software
---
