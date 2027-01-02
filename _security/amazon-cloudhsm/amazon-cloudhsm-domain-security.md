---
api_specs:
- filename: amazon-cloudhsm-hapg-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Hapg API
  slug: amazon-cloudhsm-hapg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-hapg-api-openapi.yml
- filename: amazon-cloudhsm-hsm-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Hsm API
  slug: amazon-cloudhsm-hsm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-hsm-api-openapi.yml
- filename: amazon-cloudhsm-luna-client-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Luna Client API
  slug: amazon-cloudhsm-luna-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-luna-client-api-openapi.yml
- filename: amazon-cloudhsm-operations-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Operations API
  slug: amazon-cloudhsm-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-operations-api-openapi.yml
- filename: amazon-cloudhsm-tag-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Tag API
  slug: amazon-cloudhsm-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-tag-api-openapi.yml
- filename: amazon-cloudhsm-backup-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Backup API
  slug: amazon-cloudhsm-backup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-backup-api-openapi.yml
- filename: amazon-cloudhsm-cluster-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Cluster API
  slug: amazon-cloudhsm-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-cluster-api-openapi.yml
- filename: amazon-cloudhsm-resource-policy-api-openapi.yml
  format: yaml
  label: Amazon CloudHSM Cloudhsm Resource Policy API
  slug: amazon-cloudhsm-resource-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudhsm/openapi/amazon-cloudhsm-resource-policy-api-openapi.yml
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
- host: cloudhsm.us-east-1.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon CloudHSM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon CloudHSM, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon CloudHSM
provider_slug: amazon-cloudhsm
slug: amazon-cloudhsm-domain-security
source_filename: amazon-cloudhsm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: cloudhsm.us-east-1.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-cloudhsm/security/amazon-cloudhsm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- CloudHSM
- Security
- Cryptography
- HSM
- Compliance
---
