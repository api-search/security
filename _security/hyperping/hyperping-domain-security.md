---
api_specs:
- filename: hyperping-incidents-api-openapi.yml
  format: yaml
  label: Hyperping Incidents API
  slug: hyperping-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping/openapi/hyperping-incidents-api-openapi.yml
- filename: hyperping-maintenance-api-openapi.yml
  format: yaml
  label: Hyperping Maintenance API
  slug: hyperping-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping/openapi/hyperping-maintenance-api-openapi.yml
- filename: hyperping-monitors-api-openapi.yml
  format: yaml
  label: Hyperping Monitors API
  slug: hyperping-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping/openapi/hyperping-monitors-api-openapi.yml
- filename: hyperping-outages-api-openapi.yml
  format: yaml
  label: Hyperping Outages API
  slug: hyperping-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping/openapi/hyperping-outages-api-openapi.yml
- filename: hyperping-reports-api-openapi.yml
  format: yaml
  label: Hyperping Reports API
  slug: hyperping-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping/openapi/hyperping-reports-api-openapi.yml
- filename: hyperping-status-pages-api-openapi.yml
  format: yaml
  label: Hyperping Status Pages API
  slug: hyperping-status-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping/openapi/hyperping-status-pages-api-openapi.yml
- filename: hyperping-health-checks-api-openapi.yml
  format: yaml
  label: Hyperping Health Checks API
  slug: hyperping-health-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping/openapi/hyperping-health-checks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hyperping.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hyperping.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 02:48:54 2027 GMT
  host: hyperping.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 22:26:26 2027 GMT
  host: api.hyperping.io
  hsts: null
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
name: Hyperping Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hyperping, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Hyperping
provider_slug: hyperping
slug: hyperping-domain-security
source_filename: hyperping-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hyperping.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 02:48:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hyperping.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 22:26:26 2027 GMT\n  hsts: null\ndomains:\n- domain: hyperping.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: hyperping.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hyperping/security/hyperping-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Uptime Monitoring
- Status Pages
- Incident Management
- Observability
- On-Call
---
