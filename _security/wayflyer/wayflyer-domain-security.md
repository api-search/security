---
api_specs:
- filename: wayflyer-auth-api-openapi.yml
  format: yaml
  label: Wayflyer Auth API
  slug: wayflyer-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wayflyer/openapi/wayflyer-auth-api-openapi.yml
- filename: wayflyer-company-details-api-openapi.yml
  format: yaml
  label: Wayflyer Company Details API
  slug: wayflyer-company-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wayflyer/openapi/wayflyer-company-details-api-openapi.yml
- filename: wayflyer-company-search-api-openapi.yml
  format: yaml
  label: Wayflyer Company Search API
  slug: wayflyer-company-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wayflyer/openapi/wayflyer-company-search-api-openapi.yml
- filename: wayflyer-cta-api-openapi.yml
  format: yaml
  label: Wayflyer CTA API
  slug: wayflyer-cta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wayflyer/openapi/wayflyer-cta-api-openapi.yml
- filename: wayflyer-data-upload-api-openapi.yml
  format: yaml
  label: Wayflyer Data Upload API
  slug: wayflyer-data-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wayflyer/openapi/wayflyer-data-upload-api-openapi.yml
- filename: wayflyer-documents-api-openapi.yml
  format: yaml
  label: Wayflyer Documents API
  slug: wayflyer-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wayflyer/openapi/wayflyer-documents-api-openapi.yml
- filename: wayflyer-handover-api-openapi.yml
  format: yaml
  label: Wayflyer Handover API
  slug: wayflyer-handover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wayflyer/openapi/wayflyer-handover-api-openapi.yml
- filename: wayflyer-industry-classification-api-openapi.yml
  format: yaml
  label: Wayflyer Industry Classification API
  slug: wayflyer-industry-classification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wayflyer/openapi/wayflyer-industry-classification-api-openapi.yml
- filename: wayflyer-simulation-api-openapi.yml
  format: yaml
  label: Wayflyer Simulation API
  slug: wayflyer-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wayflyer/openapi/wayflyer-simulation-api-openapi.yml
- filename: wayflyer-tracked-login-api-openapi.yml
  format: yaml
  label: Wayflyer Tracked Login API
  slug: wayflyer-tracked-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wayflyer/openapi/wayflyer-tracked-login-api-openapi.yml
- filename: wayflyer-user-details-api-openapi.yml
  format: yaml
  label: Wayflyer User Details API
  slug: wayflyer-user-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wayflyer/openapi/wayflyer-user-details-api-openapi.yml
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
  domain: wayflyer.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - miro
  - twilio
hosts:
- cert_expires: Mar 16 06:27:29 2027 GMT
  host: wayflyer.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 18:08:34 2027 GMT
  host: docs.wayflyer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: api.wayflyer.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wayflyer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wayflyer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Wayflyer
provider_slug: wayflyer
slug: wayflyer-domain-security
source_filename: wayflyer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wayflyer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 06:27:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.wayflyer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:08:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wayflyer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: wayflyer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - miro\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wayflyer/security/wayflyer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Fintech
- Embedded Finance
- Lending
- Revenue-Based Financing
- Financing
---
