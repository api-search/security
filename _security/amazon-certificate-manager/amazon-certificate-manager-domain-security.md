---
api_specs:
- filename: amazon-certificate-manager-certificates-api-openapi.yml
  format: yaml
  label: Amazon Certificate Manager Certificates API
  slug: amazon-certificate-manager-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-certificate-manager/openapi/amazon-certificate-manager-certificates-api-openapi.yml
- filename: amazon-certificate-manager-acme-account-api-openapi.yml
  format: yaml
  label: Amazon Certificate Manager Certificate Manager Acme Account API
  slug: amazon-certificate-manager-acme-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-certificate-manager/openapi/amazon-certificate-manager-acme-account-api-openapi.yml
- filename: amazon-certificate-manager-acme-domain-validation-api-openapi.yml
  format: yaml
  label: Amazon Certificate Manager Certificate Manager Acme Domain Validation API
  slug: amazon-certificate-manager-acme-domain-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-certificate-manager/openapi/amazon-certificate-manager-acme-domain-validation-api-openapi.yml
- filename: amazon-certificate-manager-acme-endpoint-api-openapi.yml
  format: yaml
  label: Amazon Certificate Manager Certificate Manager Acme Endpoint API
  slug: amazon-certificate-manager-acme-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-certificate-manager/openapi/amazon-certificate-manager-acme-endpoint-api-openapi.yml
- filename: amazon-certificate-manager-acme-external-account-binding-api-openapi.yml
  format: yaml
  label: Amazon Certificate Manager Certificate Manager Acme External Account Binding API
  slug: amazon-certificate-manager-acme-external-account-binding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-certificate-manager/openapi/amazon-certificate-manager-acme-external-account-binding-api-openapi.yml
- filename: amazon-certificate-manager-operations-api-openapi.yml
  format: yaml
  label: Amazon Certificate Manager Certificate Manager Operations API
  slug: amazon-certificate-manager-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-certificate-manager/openapi/amazon-certificate-manager-operations-api-openapi.yml
- filename: amazon-certificate-manager-tag-api-openapi.yml
  format: yaml
  label: Amazon Certificate Manager Certificate Manager Tag API
  slug: amazon-certificate-manager-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-certificate-manager/openapi/amazon-certificate-manager-tag-api-openapi.yml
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
- host: acm.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon Certificate Manager Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Certificate Manager, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Certificate Manager
provider_slug: amazon-certificate-manager
slug: amazon-certificate-manager-domain-security
source_filename: amazon-certificate-manager-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: acm.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-certificate-manager/security/amazon-certificate-manager-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Certificates
- Encryption
- Security
- SSL
- TLS
---
