---
api_specs:
- filename: firely-server-catalog-api-openapi.yml
  format: yaml
  label: Firely Catalog API
  slug: firely-server-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firely-server/openapi/firely-server-catalog-api-openapi.yml
- filename: firely-server-simplifier-net-fhir-package-api-api-openapi.yml
  format: yaml
  label: Firely Simplifier.net FHIR Package API
  slug: firely-server-simplifier-net-fhir-package-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firely-server/openapi/firely-server-simplifier-net-fhir-package-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fire.ly
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: simplifier.net
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  1 16:42:05 2027 GMT
  host: fire.ly
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 04:31:58 2027 GMT
  host: docs.fire.ly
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
- cert_expires: Apr  5 23:59:59 2027 GMT
  host: packages.simplifier.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Firely Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Firely, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Firely
provider_slug: firely-server
slug: firely-server-domain-security
source_filename: firely-server-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fire.ly\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 16:42:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.fire.ly\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 04:31:58 2027 GMT\n  hsts: false\n- host: packages.simplifier.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: fire.ly\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: simplifier.net\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/firely-server/security/firely-server-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- FHIR
- HL7
- Healthcare
- Health IT
- Interoperability
- Clinical Data
- FHIR Server
- Vonk
- Simplifier
- Forge
- Terminology
- SMART on FHIR
- Bulk Data
- CDS Hooks
- Implementation Guides
- .NET SDK
- CQL
- Profile Registry
---
