---
api_specs:
- filename: sequin-io-backfills-api-openapi.yml
  format: yaml
  label: Sequin Backfills API
  slug: sequin-io-backfills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequin-io/openapi/sequin-io-backfills-api-openapi.yml
- filename: sequin-io-http-endpoints-api-openapi.yml
  format: yaml
  label: Sequin HTTP Endpoints API
  slug: sequin-io-http-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequin-io/openapi/sequin-io-http-endpoints-api-openapi.yml
- filename: sequin-io-postgres-databases-api-openapi.yml
  format: yaml
  label: Sequin Postgres Databases API
  slug: sequin-io-postgres-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequin-io/openapi/sequin-io-postgres-databases-api-openapi.yml
- filename: sequin-io-sink-consumers-api-openapi.yml
  format: yaml
  label: Sequin Sink Consumers API
  slug: sequin-io-sink-consumers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequin-io/openapi/sequin-io-sink-consumers-api-openapi.yml
- filename: sequin-io-stream-pull-api-openapi.yml
  format: yaml
  label: Sequin Stream Pull API
  slug: sequin-io-stream-pull-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequin-io/openapi/sequin-io-stream-pull-api-openapi.yml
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
  domain: sequinstream.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May  3 23:59:59 2027 GMT
  host: sequinstream.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.sequinstream.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sequin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sequin, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Sequin
provider_slug: sequin-io
slug: sequin-io-domain-security
source_filename: sequin-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sequinstream.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.sequinstream.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sequinstream.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sequin-io/security/sequin-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Change Data Capture
- PostgreSQL
- Streaming
- Open Source
- Data Pipeline
---
