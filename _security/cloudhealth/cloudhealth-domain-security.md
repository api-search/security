---
api_specs:
- filename: cloudhealth-aws-accounts-api-openapi.yml
  format: yaml
  label: CloudHealth AWS Accounts API
  slug: cloudhealth-aws-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudhealth/openapi/cloudhealth-aws-accounts-api-openapi.yml
- filename: cloudhealth-perspectives-api-openapi.yml
  format: yaml
  label: CloudHealth Perspectives API
  slug: cloudhealth-perspectives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudhealth/openapi/cloudhealth-perspectives-api-openapi.yml
- filename: cloudhealth-reports-api-openapi.yml
  format: yaml
  label: CloudHealth Reports API
  slug: cloudhealth-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudhealth/openapi/cloudhealth-reports-api-openapi.yml
- filename: cloudhealth-search-api-openapi.yml
  format: yaml
  label: CloudHealth Search API
  slug: cloudhealth-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudhealth/openapi/cloudhealth-search-api-openapi.yml
- filename: cloudhealth-sso-api-openapi.yml
  format: yaml
  label: CloudHealth SSO API
  slug: cloudhealth-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudhealth/openapi/cloudhealth-sso-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: broadcom.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cloudhealthtech.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: www.broadcom.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: help.cloudhealthtech.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: apps.cloudhealthtech.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CloudHealth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CloudHealth, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CloudHealth
provider_slug: cloudhealth
slug: cloudhealth-domain-security
source_filename: cloudhealth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.broadcom.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: null\n- host: help.cloudhealthtech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: false\n- host: apps.cloudhealthtech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: broadcom.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cloudhealthtech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudhealth/security/cloudhealth-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cloud Cost
- Cloud Governance
- Cloud Management
- Cost Optimization
- FinOps
- Multi-Cloud
---
