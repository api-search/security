---
api_specs:
- filename: confident-cannabis-client-info-api-openapi.yml
  format: yaml
  label: Confident Cannabis Client Info API
  slug: confident-cannabis-client-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-cannabis/openapi/confident-cannabis-client-info-api-openapi.yml
- filename: confident-cannabis-clients-api-openapi.yml
  format: yaml
  label: Confident Cannabis Clients API
  slug: confident-cannabis-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-cannabis/openapi/confident-cannabis-clients-api-openapi.yml
- filename: confident-cannabis-lab-info-api-openapi.yml
  format: yaml
  label: Confident Cannabis Lab Info API
  slug: confident-cannabis-lab-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-cannabis/openapi/confident-cannabis-lab-info-api-openapi.yml
- filename: confident-cannabis-labs-api-openapi.yml
  format: yaml
  label: Confident Cannabis Labs API
  slug: confident-cannabis-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-cannabis/openapi/confident-cannabis-labs-api-openapi.yml
- filename: confident-cannabis-order-status-api-openapi.yml
  format: yaml
  label: Confident Cannabis Order Status API
  slug: confident-cannabis-order-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-cannabis/openapi/confident-cannabis-order-status-api-openapi.yml
- filename: confident-cannabis-orders-api-openapi.yml
  format: yaml
  label: Confident Cannabis Orders API
  slug: confident-cannabis-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-cannabis/openapi/confident-cannabis-orders-api-openapi.yml
- filename: confident-cannabis-reference-data-api-openapi.yml
  format: yaml
  label: Confident Cannabis Reference Data API
  slug: confident-cannabis-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-cannabis/openapi/confident-cannabis-reference-data-api-openapi.yml
- filename: confident-cannabis-sample-files-api-openapi.yml
  format: yaml
  label: Confident Cannabis Sample Files API
  slug: confident-cannabis-sample-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-cannabis/openapi/confident-cannabis-sample-files-api-openapi.yml
- filename: confident-cannabis-samples-api-openapi.yml
  format: yaml
  label: Confident Cannabis Samples API
  slug: confident-cannabis-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-cannabis/openapi/confident-cannabis-samples-api-openapi.yml
- filename: confident-cannabis-test-results-api-openapi.yml
  format: yaml
  label: Confident Cannabis Test Results API
  slug: confident-cannabis-test-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confident-cannabis/openapi/confident-cannabis-test-results-api-openapi.yml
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
name: Confident Cannabis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Confident Cannabis, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Confident Cannabis
provider_slug: confident-cannabis
slug: confident-cannabis-domain-security
source_filename: confident-cannabis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.confidentlims.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:06:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: confidentlims.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: null\n- host: api.confidentcannabis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 00:21:22 2027 GMT\n  hsts: null\ndomains:\n- domain: confidentlims.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/confident-cannabis/security/confident-cannabis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cannabis
- Laboratory
- LIMS
- Testing
- Compliance
- Certificate of Analysis
- Life Sciences
---
