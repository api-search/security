---
api_specs:
- filename: uploads-sh-files-api-openapi.yml
  format: yaml
  label: uploads.sh Files API
  slug: uploads-sh-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-files-api-openapi.yml
- filename: uploads-sh-galleries-api-openapi.yml
  format: yaml
  label: uploads.sh Galleries API
  slug: uploads-sh-galleries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-galleries-api-openapi.yml
- filename: uploads-sh-github-api-openapi.yml
  format: yaml
  label: uploads.sh GitHub API
  slug: uploads-sh-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-github-api-openapi.yml
- filename: uploads-sh-live-links-api-openapi.yml
  format: yaml
  label: uploads.sh Live links API
  slug: uploads-sh-live-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-live-links-api-openapi.yml
- filename: uploads-sh-maintenance-api-openapi.yml
  format: yaml
  label: uploads.sh Maintenance API
  slug: uploads-sh-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-maintenance-api-openapi.yml
- filename: uploads-sh-public-api-openapi.yml
  format: yaml
  label: uploads.sh Public API
  slug: uploads-sh-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-public-api-openapi.yml
- filename: uploads-sh-review-api-openapi.yml
  format: yaml
  label: uploads.sh Review API
  slug: uploads-sh-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-review-api-openapi.yml
- filename: uploads-sh-usage-api-openapi.yml
  format: yaml
  label: uploads.sh Usage API
  slug: uploads-sh-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: uploads.sh
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 21:54:26 2027 GMT
  host: uploads.sh
  hsts: false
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
- cert_expires: Jan 30 22:42:35 2027 GMT
  host: api.uploads.sh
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: uploads.sh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for uploads.sh, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: uploads.sh
provider_slug: uploads-sh
slug: uploads-sh-domain-security
source_filename: uploads-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uploads.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 21:54:26 2027 GMT\n  hsts: false\n- host: api.uploads.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 22:42:35 2027 GMT\n  hsts: null\ndomains:\n- domain: uploads.sh\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uploads-sh/security/uploads-sh-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Developer Tools
- CI
- Automation
- Screenshots
---
