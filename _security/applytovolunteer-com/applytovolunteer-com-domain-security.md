---
api_specs:
- filename: applytovolunteer-com-applications-api-openapi.yml
  format: yaml
  label: ApplyToVolunteer Applications API
  slug: applytovolunteer-com-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applytovolunteer-com/openapi/applytovolunteer-com-applications-api-openapi.yml
- filename: applytovolunteer-com-auth-api-openapi.yml
  format: yaml
  label: ApplyToVolunteer Auth API
  slug: applytovolunteer-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applytovolunteer-com/openapi/applytovolunteer-com-auth-api-openapi.yml
- filename: applytovolunteer-com-conversions-api-openapi.yml
  format: yaml
  label: ApplyToVolunteer Conversions API
  slug: applytovolunteer-com-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applytovolunteer-com/openapi/applytovolunteer-com-conversions-api-openapi.yml
- filename: applytovolunteer-com-demos-api-openapi.yml
  format: yaml
  label: ApplyToVolunteer Demos API
  slug: applytovolunteer-com-demos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applytovolunteer-com/openapi/applytovolunteer-com-demos-api-openapi.yml
- filename: applytovolunteer-com-forms-api-openapi.yml
  format: yaml
  label: ApplyToVolunteer Forms API
  slug: applytovolunteer-com-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applytovolunteer-com/openapi/applytovolunteer-com-forms-api-openapi.yml
- filename: applytovolunteer-com-me-api-openapi.yml
  format: yaml
  label: ApplyToVolunteer Me API
  slug: applytovolunteer-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applytovolunteer-com/openapi/applytovolunteer-com-me-api-openapi.yml
- filename: applytovolunteer-com-public-api-openapi.yml
  format: yaml
  label: ApplyToVolunteer Public API
  slug: applytovolunteer-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applytovolunteer-com/openapi/applytovolunteer-com-public-api-openapi.yml
- filename: applytovolunteer-com-tools-api-openapi.yml
  format: yaml
  label: ApplyToVolunteer Tools API
  slug: applytovolunteer-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applytovolunteer-com/openapi/applytovolunteer-com-tools-api-openapi.yml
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
  domain: applytovolunteer.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 13:21:22 2027 GMT
  host: applytovolunteer.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ApplyToVolunteer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ApplyToVolunteer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ApplyToVolunteer
provider_slug: applytovolunteer-com
slug: applytovolunteer-com-domain-security
source_filename: applytovolunteer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: applytovolunteer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 13:21:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: applytovolunteer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/applytovolunteer-com/security/applytovolunteer-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Volunteer
- Forms
- Software-as-a-Service
- Non-Profit
- Platform
---
