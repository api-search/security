---
api_specs:
- filename: upstash-kafka-api-openapi.yml
  format: yaml
  label: Upstash Kafka API
  slug: upstash-kafka-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upstash/openapi/upstash-kafka-api-openapi.yml
- filename: upstash-redis-api-openapi.yml
  format: yaml
  label: Upstash Redis API
  slug: upstash-redis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upstash/openapi/upstash-redis-api-openapi.yml
- filename: upstash-rediscommand-api-openapi.yml
  format: yaml
  label: Upstash RedisCommand API
  slug: upstash-rediscommand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upstash/openapi/upstash-rediscommand-api-openapi.yml
- filename: upstash-teams-api-openapi.yml
  format: yaml
  label: Upstash Teams API
  slug: upstash-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upstash/openapi/upstash-teams-api-openapi.yml
- filename: upstash-vector-api-openapi.yml
  format: yaml
  label: Upstash Vector API
  slug: upstash-vector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upstash/openapi/upstash-vector-api-openapi.yml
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
  domain: upstash.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: upstash.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 17:09:03 2027 GMT
  host: upstash.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  2 16:31:34 2027 GMT
  host: api.upstash.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: <endpoint>.upstash.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Upstash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Upstash, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Upstash
provider_slug: upstash
slug: upstash-domain-security
source_filename: upstash-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upstash.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:09:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.upstash.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 16:31:34 2027 GMT\n  hsts: null\n- host: <endpoint>.upstash.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: upstash.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: upstash.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\
  \n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upstash/security/upstash-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Serverless
- Redis
- Kafka
- Messaging
- Vector Search
- Edge Computing
- Database
---
