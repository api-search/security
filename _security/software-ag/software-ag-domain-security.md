---
api_specs:
- filename: software-ag-applications-api-openapi.yml
  format: yaml
  label: Software AG Applications API
  slug: software-ag-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-ag/openapi/software-ag-applications-api-openapi.yml
- filename: software-ag-policies-api-openapi.yml
  format: yaml
  label: Software AG Policies API
  slug: software-ag-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-ag/openapi/software-ag-policies-api-openapi.yml
- filename: software-ag-publishing-api-openapi.yml
  format: yaml
  label: Software AG Publishing API
  slug: software-ag-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-ag/openapi/software-ag-publishing-api-openapi.yml
- filename: software-ag-apis-api-openapi.yml
  format: yaml
  label: Software AG APIs API
  slug: software-ag-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-ag/openapi/software-ag-apis-api-openapi.yml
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
  domain: softwareag.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - globalsign
  - google
  - microsoft
hosts:
- host: developer.softwareag.com
  https: false
  https_record:
    present: false
- cert_expires: Mar  9 14:31:42 2027 GMT
  host: www.softwareag.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 26 08:38:54 2026 GMT
  host: documentation.softwareag.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Software AG Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Software AG, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Software AG
provider_slug: software-ag
slug: software-ag-domain-security
source_filename: software-ag-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.softwareag.com\n  https_record:\n    present: false\n  https: false\n- host: www.softwareag.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 14:31:42 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: documentation.softwareag.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 26 08:38:54 2026 GMT\n  hsts: false\ndomains:\n- domain: softwareag.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/software-ag/security/software-ag-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Management
- Enterprise Integration
- iPaaS
- webMethods
- Integration Platform
- API Gateway
---
