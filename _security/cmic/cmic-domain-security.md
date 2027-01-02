---
api_specs:
- filename: cmic-cost-tracking-api-openapi.yml
  format: yaml
  label: CMiC Cost Tracking API
  slug: cmic-cost-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cmic/openapi/cmic-cost-tracking-api-openapi.yml
- filename: cmic-documents-api-openapi.yml
  format: yaml
  label: CMiC Documents API
  slug: cmic-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cmic/openapi/cmic-documents-api-openapi.yml
- filename: cmic-equipment-api-openapi.yml
  format: yaml
  label: CMiC Equipment API
  slug: cmic-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cmic/openapi/cmic-equipment-api-openapi.yml
- filename: cmic-jobs-api-openapi.yml
  format: yaml
  label: CMiC Jobs API
  slug: cmic-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cmic/openapi/cmic-jobs-api-openapi.yml
- filename: cmic-projects-api-openapi.yml
  format: yaml
  label: CMiC Projects API
  slug: cmic-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cmic/openapi/cmic-projects-api-openapi.yml
- filename: cmic-subcontractors-api-openapi.yml
  format: yaml
  label: CMiC Subcontractors API
  slug: cmic-subcontractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cmic/openapi/cmic-subcontractors-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "godaddy.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cmicglobal.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - amazon-ses
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb  1 12:00:44 2027 GMT
  host: cmicglobal.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 16:20:34 2027 GMT
  host: developers.cmicglobal.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: docs.cmicglobal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CMiC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CMiC, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: CMiC
provider_slug: cmic
slug: cmic-domain-security
source_filename: cmic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cmicglobal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 12:00:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.cmicglobal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 16:20:34 2027 GMT\n  hsts: null\n- host: docs.cmicglobal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cmicglobal.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"godaddy.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n\
  \  - amazon-ses\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cmic/security/cmic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Construction
- ERP
- Finance
- Project Management
---
