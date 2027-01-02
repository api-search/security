---
api_specs:
- filename: definedcrowd-deliverables-api-openapi.yml
  format: yaml
  label: Defined.ai (DefinedCrowd) Deliverables API
  slug: definedcrowd-deliverables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/definedcrowd/openapi/definedcrowd-deliverables-api-openapi.yml
- filename: definedcrowd-input-units-api-openapi.yml
  format: yaml
  label: Defined.ai (DefinedCrowd) Input Units API
  slug: definedcrowd-input-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/definedcrowd/openapi/definedcrowd-input-units-api-openapi.yml
- filename: definedcrowd-jobs-api-openapi.yml
  format: yaml
  label: Defined.ai (DefinedCrowd) Jobs API
  slug: definedcrowd-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/definedcrowd/openapi/definedcrowd-jobs-api-openapi.yml
- filename: definedcrowd-mean-opinion-score-api-openapi.yml
  format: yaml
  label: Defined.ai (DefinedCrowd) Mean Opinion Score API
  slug: definedcrowd-mean-opinion-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/definedcrowd/openapi/definedcrowd-mean-opinion-score-api-openapi.yml
- filename: definedcrowd-project-management-api-openapi.yml
  format: yaml
  label: Defined.ai (DefinedCrowd) Project Management API
  slug: definedcrowd-project-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/definedcrowd/openapi/definedcrowd-project-management-api-openapi.yml
- filename: definedcrowd-pronunciation-validation-api-openapi.yml
  format: yaml
  label: Defined.ai (DefinedCrowd) Pronunciation Validation API
  slug: definedcrowd-pronunciation-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/definedcrowd/openapi/definedcrowd-pronunciation-validation-api-openapi.yml
- filename: definedcrowd-subscriptions-api-openapi.yml
  format: yaml
  label: Defined.ai (DefinedCrowd) Subscriptions API
  slug: definedcrowd-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/definedcrowd/openapi/definedcrowd-subscriptions-api-openapi.yml
- filename: definedcrowd-supported-languages-api-openapi.yml
  format: yaml
  label: Defined.ai (DefinedCrowd) Supported Languages API
  slug: definedcrowd-supported-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/definedcrowd/openapi/definedcrowd-supported-languages-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: definedcrowd.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - google
  - microsoft
  - miro
  - slack
hosts:
- cert_expires: Mar  2 19:11:52 2027 GMT
  host: www.definedcrowd.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  2 19:11:52 2027 GMT
  host: developers.definedcrowd.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  2 19:11:52 2027 GMT
  host: api.production-na01.definedcrowd.com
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
name: Defined.ai (DefinedCrowd) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Defined.ai (DefinedCrowd), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Defined.ai (DefinedCrowd)
provider_slug: definedcrowd
slug: definedcrowd-domain-security
source_filename: definedcrowd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.definedcrowd.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 19:11:52 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: developers.definedcrowd.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 19:11:52 2027 GMT\n  hsts: false\n- host: api.production-na01.definedcrowd.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 19:11:52 2027 GMT\n  hsts: null\ndomains:\n- domain: definedcrowd.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/definedcrowd/security/definedcrowd-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Training Data
- Data Marketplace
- Machine Learning
- Data Annotation
- Speech Data
- Natural Language Processing
- Crowdsourcing
- Artificial Intelligence
---
