---
api_specs:
- filename: kafka-connect-connector-plugins-api-openapi.yml
  format: yaml
  label: Kafka Connect Connector Plugins API
  slug: kafka-connect-connector-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kafka-connect/openapi/kafka-connect-connector-plugins-api-openapi.yml
- filename: kafka-connect-connectors-api-openapi.yml
  format: yaml
  label: Kafka Connect Connectors API
  slug: kafka-connect-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kafka-connect/openapi/kafka-connect-connectors-api-openapi.yml
- filename: kafka-connect-kafka-connect-rest-api-api-openapi.yml
  format: yaml
  label: Kafka Connect Kafka Connect REST API
  slug: kafka-connect-kafka-connect-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kafka-connect/openapi/kafka-connect-kafka-connect-rest-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apache.org
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: kafka.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kafka Connect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kafka Connect, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kafka Connect
provider_slug: kafka-connect
slug: kafka-connect-domain-security
source_filename: kafka-connect-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kafka.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kafka-connect/security/kafka-connect-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache Kafka
- Connectors
- Data Integration
- ETL
- Streaming
---
