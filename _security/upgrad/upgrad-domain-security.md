---
api_specs:
- filename: upgrad-admin-controller-api-openapi.yml
  format: yaml
  label: upGrad Admin Controller API
  slug: upgrad-admin-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-admin-controller-api-openapi.yml
- filename: upgrad-business-type-controller-api-openapi.yml
  format: yaml
  label: upGrad Business Type Controller API
  slug: upgrad-business-type-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-business-type-controller-api-openapi.yml
- filename: upgrad-commission-rule-controller-api-openapi.yml
  format: yaml
  label: upGrad Commission Rule Controller API
  slug: upgrad-commission-rule-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-commission-rule-controller-api-openapi.yml
- filename: upgrad-form-config-controller-api-openapi.yml
  format: yaml
  label: upGrad Form Config Controller API
  slug: upgrad-form-config-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-form-config-controller-api-openapi.yml
- filename: upgrad-leader-board-controller-api-openapi.yml
  format: yaml
  label: upGrad Leader Board Controller API
  slug: upgrad-leader-board-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-leader-board-controller-api-openapi.yml
- filename: upgrad-learner-invoice-credit-note-controller-api-openapi.yml
  format: yaml
  label: upGrad Learner Invoice Credit Note Controller API
  slug: upgrad-learner-invoice-credit-note-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-learner-invoice-credit-note-controller-api-openapi.yml
- filename: upgrad-login-list-controller-api-openapi.yml
  format: yaml
  label: upGrad Login List Controller API
  slug: upgrad-login-list-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-login-list-controller-api-openapi.yml
- filename: upgrad-login-list-upload-controller-api-openapi.yml
  format: yaml
  label: upGrad Login List Upload Controller API
  slug: upgrad-login-list-upload-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-login-list-upload-controller-api-openapi.yml
- filename: upgrad-master-data-controller-api-openapi.yml
  format: yaml
  label: upGrad Master Data Controller API
  slug: upgrad-master-data-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-master-data-controller-api-openapi.yml
- filename: upgrad-micro-interaction-notification-controller-api-openapi.yml
  format: yaml
  label: upGrad Micro Interaction Notification Controller API
  slug: upgrad-micro-interaction-notification-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-micro-interaction-notification-controller-api-openapi.yml
- filename: upgrad-partner-controller-api-openapi.yml
  format: yaml
  label: upGrad Partner Controller API
  slug: upgrad-partner-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-partner-controller-api-openapi.yml
- filename: upgrad-partner-document-controller-api-openapi.yml
  format: yaml
  label: upGrad Partner Document Controller API
  slug: upgrad-partner-document-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-partner-document-controller-api-openapi.yml
- filename: upgrad-partner-invoice-credit-note-controller-api-openapi.yml
  format: yaml
  label: upGrad Partner Invoice Credit Note Controller API
  slug: upgrad-partner-invoice-credit-note-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-partner-invoice-credit-note-controller-api-openapi.yml
- filename: upgrad-program-key-cache-controller-api-openapi.yml
  format: yaml
  label: upGrad Program Key Cache Controller API
  slug: upgrad-program-key-cache-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-program-key-cache-controller-api-openapi.yml
- filename: upgrad-prospect-controller-api-openapi.yml
  format: yaml
  label: upGrad Prospect Controller API
  slug: upgrad-prospect-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-prospect-controller-api-openapi.yml
- filename: upgrad-status-controller-api-openapi.yml
  format: yaml
  label: upGrad Status Controller API
  slug: upgrad-status-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-status-controller-api-openapi.yml
- filename: upgrad-store-controller-api-openapi.yml
  format: yaml
  label: upGrad Store Controller API
  slug: upgrad-store-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-store-controller-api-openapi.yml
- filename: upgrad-team-member-controller-api-openapi.yml
  format: yaml
  label: upGrad Team Member Controller API
  slug: upgrad-team-member-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrad/openapi/upgrad-team-member-controller-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: upgrad.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
  - sendgrid
hosts:
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: www.upgrad.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 11:10:24 2027 GMT
  host: partner.upgrad.com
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
- cert_expires: Feb  5 16:29:08 2027 GMT
  host: learner-analytics-rest.upgrad.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: upGrad Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for upGrad, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: upGrad
provider_slug: upgrad
slug: upgrad-domain-security
source_filename: upgrad-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.upgrad.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: partner.upgrad.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 11:10:24 2027 GMT\n  hsts: null\n- host: learner-analytics-rest.upgrad.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 16:29:08 2027 GMT\n  hsts: null\ndomains:\n- domain: upgrad.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n\
  \  - facebook\n  - google\n  - microsoft\n  - sendgrid\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upgrad/security/upgrad-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- EdTech
- E-Learning
- Higher Education
- Certification
- Learning Analytics
- Partner Management
- India
---
