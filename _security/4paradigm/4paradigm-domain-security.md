---
api_specs:
- filename: 4paradigm-account-api-openapi.yml
  format: yaml
  label: 4Paradigm Account API
  slug: 4paradigm-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4paradigm/openapi/4paradigm-account-api-openapi.yml
- filename: 4paradigm-applications-api-openapi.yml
  format: yaml
  label: 4Paradigm Applications API
  slug: 4paradigm-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4paradigm/openapi/4paradigm-applications-api-openapi.yml
- filename: 4paradigm-competition-api-openapi.yml
  format: yaml
  label: 4Paradigm Competition API
  slug: 4paradigm-competition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4paradigm/openapi/4paradigm-competition-api-openapi.yml
- filename: 4paradigm-computeunit-api-openapi.yml
  format: yaml
  label: 4Paradigm Computeunit API
  slug: 4paradigm-computeunit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4paradigm/openapi/4paradigm-computeunit-api-openapi.yml
- filename: 4paradigm-computing-resource-api-openapi.yml
  format: yaml
  label: 4Paradigm Computing Resource API
  slug: 4paradigm-computing-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4paradigm/openapi/4paradigm-computing-resource-api-openapi.yml
- filename: 4paradigm-environments-api-openapi.yml
  format: yaml
  label: 4Paradigm Environments API
  slug: 4paradigm-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4paradigm/openapi/4paradigm-environments-api-openapi.yml
- filename: 4paradigm-finished-api-openapi.yml
  format: yaml
  label: 4Paradigm Finished API
  slug: 4paradigm-finished-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4paradigm/openapi/4paradigm-finished-api-openapi.yml
- filename: 4paradigm-images-api-openapi.yml
  format: yaml
  label: 4Paradigm Images API
  slug: 4paradigm-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4paradigm/openapi/4paradigm-images-api-openapi.yml
- filename: 4paradigm-logs-api-openapi.yml
  format: yaml
  label: 4Paradigm Logs API
  slug: 4paradigm-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4paradigm/openapi/4paradigm-logs-api-openapi.yml
- filename: 4paradigm-releases-api-openapi.yml
  format: yaml
  label: 4Paradigm Releases API
  slug: 4paradigm-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4paradigm/openapi/4paradigm-releases-api-openapi.yml
- filename: 4paradigm-storage-api-openapi.yml
  format: yaml
  label: 4Paradigm Storage API
  slug: 4paradigm-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4paradigm/openapi/4paradigm-storage-api-openapi.yml
- filename: 4paradigm-users-api-openapi.yml
  format: yaml
  label: 4Paradigm Users API
  slug: 4paradigm-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4paradigm/openapi/4paradigm-users-api-openapi.yml
- filename: 4paradigm-app-store-api-openapi.yml
  format: yaml
  label: 4Paradigm App Store API
  slug: 4paradigm-app-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4paradigm/openapi/4paradigm-app-store-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 4paradigm.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openmldb.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 17 06:59:59 2027 GMT
  host: www.4paradigm.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  4 01:33:52 2027 GMT
  host: openmldb.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 4Paradigm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 4Paradigm, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 4Paradigm
provider_slug: 4paradigm
slug: 4paradigm-domain-security
source_filename: 4paradigm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.4paradigm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 17 06:59:59 2027 GMT\n  hsts: false\n- host: openmldb.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:33:52 2027 GMT\n  hsts: null\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: 4paradigm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: openmldb.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n \
  \ tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/4paradigm/security/4paradigm-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Feature Store
- Database
- Open Source
- MLOps
- Agents
- Robotics
- Kubernetes
---
