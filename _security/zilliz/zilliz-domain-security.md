---
api_specs:
- filename: zilliz-cloud-providers-api-openapi.yml
  format: yaml
  label: Zilliz Cloud Providers API
  slug: zilliz-cloud-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zilliz/openapi/zilliz-cloud-providers-api-openapi.yml
- filename: zilliz-clusters-api-openapi.yml
  format: yaml
  label: Zilliz Clusters API
  slug: zilliz-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zilliz/openapi/zilliz-clusters-api-openapi.yml
- filename: zilliz-collections-api-openapi.yml
  format: yaml
  label: Zilliz Collections API
  slug: zilliz-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zilliz/openapi/zilliz-collections-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zilliz.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: May  4 23:59:59 2027 GMT
  host: zilliz.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May  4 23:59:59 2027 GMT
  host: docs.zilliz.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 27 00:27:03 2027 GMT
  host: api.cloud.zilliz.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zilliz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zilliz, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zilliz
provider_slug: zilliz
slug: zilliz-domain-security
source_filename: zilliz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zilliz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: false\n- host: docs.zilliz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: false\n- host: api.cloud.zilliz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 00:27:03 2027 GMT\n  hsts: null\ndomains:\n- domain: zilliz.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zilliz/security/zilliz-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Vector Search
- Artificial Intelligence
- Cloud
- Milvus
- Managed
---
