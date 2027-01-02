---
api_specs:
- filename: amazon-firewall-manager-admin-accounts-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Admin Accounts API
  slug: amazon-firewall-manager-admin-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-admin-accounts-api-openapi.yml
- filename: amazon-firewall-manager-compliance-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Compliance API
  slug: amazon-firewall-manager-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-compliance-api-openapi.yml
- filename: amazon-firewall-manager-member-accounts-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Member Accounts API
  slug: amazon-firewall-manager-member-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-member-accounts-api-openapi.yml
- filename: amazon-firewall-manager-policies-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Policies API
  slug: amazon-firewall-manager-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-policies-api-openapi.yml
- filename: amazon-firewall-manager-resources-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Resources API
  slug: amazon-firewall-manager-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-resources-api-openapi.yml
- filename: amazon-firewall-manager-apps-list-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Firewall Manager Apps List API
  slug: amazon-firewall-manager-apps-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-apps-list-api-openapi.yml
- filename: amazon-firewall-manager-notification-channel-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Firewall Manager Notification Channel API
  slug: amazon-firewall-manager-notification-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-notification-channel-api-openapi.yml
- filename: amazon-firewall-manager-operations-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Firewall Manager Operations API
  slug: amazon-firewall-manager-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-operations-api-openapi.yml
- filename: amazon-firewall-manager-protocols-list-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Firewall Manager Protocols List API
  slug: amazon-firewall-manager-protocols-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-protocols-list-api-openapi.yml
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
- host: fms.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon Firewall Manager Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Firewall Manager, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Firewall Manager
provider_slug: amazon-firewall-manager
slug: amazon-firewall-manager-domain-security
source_filename: amazon-firewall-manager-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: fms.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-firewall-manager/security/amazon-firewall-manager-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Compliance
- Firewall
- Network Security
- Security
---
