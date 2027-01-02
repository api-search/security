---
api_specs:
- filename: amazon-lex-bots-api-openapi.yml
  format: yaml
  label: Amazon Lex Bots API
  slug: amazon-lex-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-bots-api-openapi.yml
- filename: amazon-lex-builtins-api-openapi.yml
  format: yaml
  label: Amazon Lex Builtins API
  slug: amazon-lex-builtins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-builtins-api-openapi.yml
- filename: amazon-lex-createuploadurl-api-openapi.yml
  format: yaml
  label: Amazon Lex Createuploadurl API
  slug: amazon-lex-createuploadurl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-createuploadurl-api-openapi.yml
- filename: amazon-lex-exports-api-openapi.yml
  format: yaml
  label: Amazon Lex Exports API
  slug: amazon-lex-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-exports-api-openapi.yml
- filename: amazon-lex-imports-api-openapi.yml
  format: yaml
  label: Amazon Lex Imports API
  slug: amazon-lex-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-imports-api-openapi.yml
- filename: amazon-lex-policy-api-openapi.yml
  format: yaml
  label: Amazon Lex Policy API
  slug: amazon-lex-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-policy-api-openapi.yml
- filename: amazon-lex-tags-api-openapi.yml
  format: yaml
  label: Amazon Lex Tags API
  slug: amazon-lex-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-tags-api-openapi.yml
- filename: amazon-lex-testexecutions-api-openapi.yml
  format: yaml
  label: Amazon Lex Testexecutions API
  slug: amazon-lex-testexecutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-testexecutions-api-openapi.yml
- filename: amazon-lex-testsetdiscrepancy-api-openapi.yml
  format: yaml
  label: Amazon Lex Testsetdiscrepancy API
  slug: amazon-lex-testsetdiscrepancy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-testsetdiscrepancy-api-openapi.yml
- filename: amazon-lex-testsetgenerations-api-openapi.yml
  format: yaml
  label: Amazon Lex Testsetgenerations API
  slug: amazon-lex-testsetgenerations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-testsetgenerations-api-openapi.yml
- filename: amazon-lex-testsets-api-openapi.yml
  format: yaml
  label: Amazon Lex Testsets API
  slug: amazon-lex-testsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-testsets-api-openapi.yml
- filename: amazon-lex-aliases-api-openapi.yml
  format: yaml
  label: Amazon Lex Lex Aliases API
  slug: amazon-lex-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-aliases-api-openapi.yml
- filename: amazon-lex-channels-api-openapi.yml
  format: yaml
  label: Amazon Lex Lex Channels API
  slug: amazon-lex-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-channels-api-openapi.yml
- filename: amazon-lex-migrations-api-openapi.yml
  format: yaml
  label: Amazon Lex Lex Migrations API
  slug: amazon-lex-migrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-migrations-api-openapi.yml
- filename: amazon-lex-operations-api-openapi.yml
  format: yaml
  label: Amazon Lex Lex Operations API
  slug: amazon-lex-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-operations-api-openapi.yml
- filename: amazon-lex-versions-api-openapi.yml
  format: yaml
  label: Amazon Lex Lex Versions API
  slug: amazon-lex-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-versions-api-openapi.yml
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
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 26 05:01:14 2027 GMT
  host: docs.aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 18 06:13:31 2027 GMT
  host: models-v2-lex.us-east-1.amazonaws.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Amazon Lex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Lex, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Lex
provider_slug: amazon-lex
slug: amazon-lex-domain-security
source_filename: amazon-lex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: docs.aws.amazon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 05:01:14 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: models-v2-lex.us-east-1.amazonaws.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 06:13:31 2027 GMT\n  hsts: null\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-lex/security/amazon-lex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Conversational AI
- Chatbots
- Natural Language Processing
- Speech
- Voice
- Contact Center
- Customer Service
- Amazon Web Services
---
