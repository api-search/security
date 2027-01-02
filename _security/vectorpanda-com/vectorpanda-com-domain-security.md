---
api_specs:
- filename: vectorpanda-com-collections-api-openapi.yml
  format: yaml
  label: vectorpanda-com Collections API
  slug: vectorpanda-com-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorpanda-com/openapi/vectorpanda-com-collections-api-openapi.yml
- filename: vectorpanda-com-health-api-openapi.yml
  format: yaml
  label: vectorpanda-com Health API
  slug: vectorpanda-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorpanda-com/openapi/vectorpanda-com-health-api-openapi.yml
- filename: vectorpanda-com-query-api-openapi.yml
  format: yaml
  label: vectorpanda-com Query API
  slug: vectorpanda-com-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorpanda-com/openapi/vectorpanda-com-query-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vectorpanda.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 19:08:26 2027 GMT
  host: www.vectorpanda.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 30 19:08:26 2027 GMT
  host: api.vectorpanda.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: vectorpanda-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for vectorpanda-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: vectorpanda-com
provider_slug: vectorpanda-com
slug: vectorpanda-com-domain-security
source_filename: vectorpanda-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vectorpanda.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 30 19:08:26 2027 GMT\n  hsts: false\n- host: api.vectorpanda.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 30 19:08:26 2027 GMT\n  hsts: false\ndomains:\n- domain: vectorpanda.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vectorpanda-com/security/vectorpanda-com-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Artificial Intelligence
- Vector Search
- Semantic Search
- Embeddings
---
