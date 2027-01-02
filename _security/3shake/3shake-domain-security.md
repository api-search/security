---
api_specs:
- filename: 3shake-accounts-api-openapi.yml
  format: yaml
  label: 3-shake Accounts API
  slug: 3shake-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3shake/openapi/3shake-accounts-api-openapi.yml
- filename: 3shake-auth-api-openapi.yml
  format: yaml
  label: 3-shake Auth API
  slug: 3shake-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3shake/openapi/3shake-auth-api-openapi.yml
- filename: 3shake-integrations-api-openapi.yml
  format: yaml
  label: 3-shake Integrations API
  slug: 3shake-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3shake/openapi/3shake-integrations-api-openapi.yml
- filename: 3shake-projects-api-openapi.yml
  format: yaml
  label: 3-shake Projects API
  slug: 3shake-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3shake/openapi/3shake-projects-api-openapi.yml
- filename: 3shake-workflows-api-openapi.yml
  format: yaml
  label: 3-shake Workflows API
  slug: 3shake-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3shake/openapi/3shake-workflows-api-openapi.yml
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
  domain: 3-shake.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
  - notion
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: securify.jp
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun 16 00:21:22 2027 GMT
  host: 3-shake.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 00:58:44 2027 GMT
  host: help-scan.securify.jp
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 02:08:49 2027 GMT
  host: scan.securify.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 3-shake Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 3-shake, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: 3-shake
provider_slug: 3shake
slug: 3shake-domain-security
source_filename: 3shake-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 3-shake.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 00:21:22 2027 GMT\n  hsts: false\n- host: help-scan.securify.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 00:58:44 2027 GMT\n  hsts: null\n- host: scan.securify.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 02:08:49 2027 GMT\n  hsts: false\ndomains:\n- domain: 3-shake.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: securify.jp\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/3shake/security/3shake-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- SRE
- Data Integration
- ETL
- iPaaS
- Workflow Automation
- Vulnerability Scanning
- Attack Surface Management
- Cloud Security
- DevSecOps
- SBOM
- Kubernetes
- Japan
---
