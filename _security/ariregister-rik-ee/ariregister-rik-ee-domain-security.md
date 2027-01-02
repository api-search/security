---
api_specs:
- filename: ariregister-rik-ee-beneficialowners-api-openapi.yml
  format: yaml
  label: Estonian e-Business Register (RIK) Beneficial Owners API
  slug: ariregister-rik-ee-beneficialowners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariregister-rik-ee/openapi/ariregister-rik-ee-beneficialowners-api-openapi.yml
- filename: ariregister-rik-ee-company-api-openapi.yml
  format: yaml
  label: Estonian e-Business Register (RIK) Company API
  slug: ariregister-rik-ee-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariregister-rik-ee/openapi/ariregister-rik-ee-company-api-openapi.yml
- filename: ariregister-rik-ee-keylogin-api-openapi.yml
  format: yaml
  label: Estonian e-Business Register (RIK) Key Login API
  slug: ariregister-rik-ee-keylogin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariregister-rik-ee/openapi/ariregister-rik-ee-keylogin-api-openapi.yml
- filename: ariregister-rik-ee-person-api-openapi.yml
  format: yaml
  label: Estonian e-Business Register (RIK) Person API
  slug: ariregister-rik-ee-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariregister-rik-ee/openapi/ariregister-rik-ee-person-api-openapi.yml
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
  domain: rik.ee
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
hosts:
- cert_expires: Feb 20 04:18:28 2027 GMT
  host: ariregister.rik.ee
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 18:06:03 2027 GMT
  host: avaandmed.ariregister.rik.ee
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: ariregxmlv6.rik.ee
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Estonian e-Business Register (RIK) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Estonian e-Business Register (RIK), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Estonian e-Business Register (RIK)
provider_slug: ariregister-rik-ee
slug: ariregister-rik-ee-domain-security
source_filename: ariregister-rik-ee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ariregister.rik.ee\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 04:18:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: avaandmed.ariregister.rik.ee\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 18:06:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ariregxmlv6.rik.ee\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: rik.ee\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ariregister-rik-ee/security/ariregister-rik-ee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Government
- Business Registry
- Open Data
- Estonia
- Beneficial Ownership
- SOAP
- KYB
---
