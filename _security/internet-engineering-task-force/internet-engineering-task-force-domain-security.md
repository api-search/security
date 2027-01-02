---
api_specs:
- filename: internet-engineering-task-force-documents-api-openapi.yml
  format: yaml
  label: Internet Engineering Task Force Documents API
  slug: internet-engineering-task-force-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/internet-engineering-task-force/openapi/internet-engineering-task-force-documents-api-openapi.yml
- filename: internet-engineering-task-force-framework-api-api-openapi.yml
  format: yaml
  label: Internet Engineering Task Force Framework API
  slug: internet-engineering-task-force-framework-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/internet-engineering-task-force/openapi/internet-engineering-task-force-framework-api-api-openapi.yml
- filename: internet-engineering-task-force-identity-api-openapi.yml
  format: yaml
  label: Internet Engineering Task Force Identity API
  slug: internet-engineering-task-force-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/internet-engineering-task-force/openapi/internet-engineering-task-force-identity-api-openapi.yml
- filename: internet-engineering-task-force-iesg-api-openapi.yml
  format: yaml
  label: Internet Engineering Task Force IESG API
  slug: internet-engineering-task-force-iesg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/internet-engineering-task-force/openapi/internet-engineering-task-force-iesg-api-openapi.yml
- filename: internet-engineering-task-force-meetings-api-openapi.yml
  format: yaml
  label: Internet Engineering Task Force Meetings API
  slug: internet-engineering-task-force-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/internet-engineering-task-force/openapi/internet-engineering-task-force-meetings-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ietf.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rfc-editor.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 19:36:47 2027 GMT
  host: www.ietf.org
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
- cert_expires: Mar  8 15:20:42 2027 GMT
  host: www.rfc-editor.org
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
- cert_expires: Jan 31 19:36:47 2027 GMT
  host: datatracker.ietf.org
  hsts: true
  hsts_max_age: 3600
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Internet Engineering Task Force Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Internet Engineering Task Force, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Internet Engineering Task Force
provider_slug: internet-engineering-task-force
slug: internet-engineering-task-force-domain-security
source_filename: internet-engineering-task-force-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ietf.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 19:36:47 2027 GMT\n  hsts: false\n- host: www.rfc-editor.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 15:20:42 2027 GMT\n  hsts: false\n- host: datatracker.ietf.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 19:36:47 2027 GMT\n  hsts: true\n  hsts_max_age: 3600\ndomains:\n- domain: ietf.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: rfc-editor.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/internet-engineering-task-force/security/internet-engineering-task-force-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Internet
- Protocol
- RFC
- Standards
- Working Groups
---
