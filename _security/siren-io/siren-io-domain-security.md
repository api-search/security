---
api_specs:
- filename: siren-io-collections-api-openapi.yml
  format: yaml
  label: Siren Collections API
  slug: siren-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siren-io/openapi/siren-io-collections-api-openapi.yml
- filename: siren-io-entity-tables-api-openapi.yml
  format: yaml
  label: Siren Entity Tables API
  slug: siren-io-entity-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siren-io/openapi/siren-io-entity-tables-api-openapi.yml
- filename: siren-io-generate-query-api-openapi.yml
  format: yaml
  label: Siren Generate Query API
  slug: siren-io-generate-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siren-io/openapi/siren-io-generate-query-api-openapi.yml
- filename: siren-io-health-api-openapi.yml
  format: yaml
  label: Siren Health API
  slug: siren-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siren-io/openapi/siren-io-health-api-openapi.yml
- filename: siren-io-operations-api-openapi.yml
  format: yaml
  label: Siren Operations API
  slug: siren-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siren-io/openapi/siren-io-operations-api-openapi.yml
- filename: siren-io-status-api-openapi.yml
  format: yaml
  label: Siren Status API
  slug: siren-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siren-io/openapi/siren-io-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issuewild "letsencrypt.org"
  - 0 iodef "mailto:security@siren.io"
  - 128 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: siren.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jan 26 11:04:51 2027 GMT
  host: siren.io
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 03:13:42 2027 GMT
  host: docs.siren.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Siren Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Siren, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Siren
provider_slug: siren-io
slug: siren-io-domain-security
source_filename: siren-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: siren.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 11:04:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: docs.siren.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 03:13:42 2027 GMT\n  hsts: false\ndomains:\n- domain: siren.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@siren.io\"\n  - 128 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/siren-io/security/siren-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Investigative Intelligence
- Search
- Link Analysis
- Elasticsearch
- Data Analytics
---
