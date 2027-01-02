---
api_specs:
- filename: amazon-private-ca-aws-certificate-manager-private-certificate-authority-api-openapi.yml
  format: yaml
  label: Amazon Private CA AWS Certificate Manager Private Certificate Authority API
  slug: amazon-private-ca-aws-certificate-manager-private-certificate-authority-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-aws-certificate-manager-private-certificate-authority-api-openapi.yml
- filename: amazon-private-ca-accesscontrolentries-api-openapi.yml
  format: yaml
  label: Amazon Private CA Private Ca Accesscontrolentries API
  slug: amazon-private-ca-accesscontrolentries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-accesscontrolentries-api-openapi.yml
- filename: amazon-private-ca-connectors-api-openapi.yml
  format: yaml
  label: Amazon Private CA Private Ca Connectors API
  slug: amazon-private-ca-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-connectors-api-openapi.yml
- filename: amazon-private-ca-directoryregistrations-api-openapi.yml
  format: yaml
  label: Amazon Private CA Private Ca Directoryregistrations API
  slug: amazon-private-ca-directoryregistrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-directoryregistrations-api-openapi.yml
- filename: amazon-private-ca-operations-api-openapi.yml
  format: yaml
  label: Amazon Private CA Private Ca Operations API
  slug: amazon-private-ca-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-operations-api-openapi.yml
- filename: amazon-private-ca-serviceprincipalnames-api-openapi.yml
  format: yaml
  label: Amazon Private CA Private Ca Serviceprincipalnames API
  slug: amazon-private-ca-serviceprincipalnames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-serviceprincipalnames-api-openapi.yml
- filename: amazon-private-ca-tags-api-openapi.yml
  format: yaml
  label: Amazon Private CA Private Ca Tags API
  slug: amazon-private-ca-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-tags-api-openapi.yml
- filename: amazon-private-ca-templates-api-openapi.yml
  format: yaml
  label: Amazon Private CA Private Ca Templates API
  slug: amazon-private-ca-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-templates-api-openapi.yml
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Amazon Private CA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Private CA, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Private CA
provider_slug: amazon-private-ca
slug: amazon-private-ca-domain-security
source_filename: amazon-private-ca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-private-ca/security/amazon-private-ca-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Certificate Authority
- Certificates
- PKI
- Security
- X.509
- TLS
- IoT
---
