---
api_specs:
- filename: kodjin-auth-api-openapi.yml
  format: yaml
  label: Kodjin Auth API
  slug: kodjin-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kodjin/openapi/kodjin-auth-api-openapi.yml
- filename: kodjin-fhir-api-openapi.yml
  format: yaml
  label: Kodjin Fhir API
  slug: kodjin-fhir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kodjin/openapi/kodjin-fhir-api-openapi.yml
- filename: kodjin-patient-api-openapi.yml
  format: yaml
  label: Kodjin Patient API
  slug: kodjin-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kodjin/openapi/kodjin-patient-api-openapi.yml
- filename: kodjin-terminology-api-openapi.yml
  format: yaml
  label: Kodjin Terminology API
  slug: kodjin-terminology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kodjin/openapi/kodjin-terminology-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kodjin.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: elationemr.com
  mta_sts: false
  mx: 10
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  2 12:55:43 2027 GMT
  host: kodjin.com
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
- cert_expires: Jan 28 10:44:46 2027 GMT
  host: docs.kodjin.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 23:59:59 2027 GMT
  host: sandbox.fhir.elationemr.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kodjin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kodjin, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Kodjin
provider_slug: kodjin
slug: kodjin-domain-security
source_filename: kodjin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kodjin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:55:43 2027 GMT\n  hsts: false\n- host: docs.kodjin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 10:44:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: sandbox.fhir.elationemr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: kodjin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: elationemr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 10\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kodjin/security/kodjin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Low-Code
- Platform
- Automation
- Integration
---
