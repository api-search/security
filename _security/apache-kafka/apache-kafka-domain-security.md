---
api_specs:
- filename: kafka-messaging.yml
  format: yaml
  label: Apache Kafka Messaging API
  slug: kafka-messaging-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/apache-kafka/asyncapi/kafka-messaging.yml
- filename: apache-kafka-acl-api-openapi.yml
  format: yaml
  label: Apache Kafka ACL API
  slug: apache-kafka-acl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-kafka/openapi/apache-kafka-acl-api-openapi.yml
- filename: apache-kafka-broker-api-openapi.yml
  format: yaml
  label: Apache Kafka Broker API
  slug: apache-kafka-broker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-kafka/openapi/apache-kafka-broker-api-openapi.yml
- filename: apache-kafka-cluster-api-openapi.yml
  format: yaml
  label: Apache Kafka Cluster API
  slug: apache-kafka-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-kafka/openapi/apache-kafka-cluster-api-openapi.yml
- filename: apache-kafka-connectors-api-openapi.yml
  format: yaml
  label: Apache Kafka Connectors API
  slug: apache-kafka-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-kafka/openapi/apache-kafka-connectors-api-openapi.yml
- filename: apache-kafka-consumer-group-api-openapi.yml
  format: yaml
  label: Apache Kafka Consumer Group API
  slug: apache-kafka-consumer-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-kafka/openapi/apache-kafka-consumer-group-api-openapi.yml
- filename: apache-kafka-offsets-api-openapi.yml
  format: yaml
  label: Apache Kafka Offsets API
  slug: apache-kafka-offsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-kafka/openapi/apache-kafka-offsets-api-openapi.yml
- filename: apache-kafka-partition-api-openapi.yml
  format: yaml
  label: Apache Kafka Partition API
  slug: apache-kafka-partition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-kafka/openapi/apache-kafka-partition-api-openapi.yml
- filename: apache-kafka-plugins-api-openapi.yml
  format: yaml
  label: Apache Kafka Plugins API
  slug: apache-kafka-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-kafka/openapi/apache-kafka-plugins-api-openapi.yml
- filename: apache-kafka-records-api-openapi.yml
  format: yaml
  label: Apache Kafka Records API
  slug: apache-kafka-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-kafka/openapi/apache-kafka-records-api-openapi.yml
- filename: apache-kafka-tasks-api-openapi.yml
  format: yaml
  label: Apache Kafka Tasks API
  slug: apache-kafka-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-kafka/openapi/apache-kafka-tasks-api-openapi.yml
- filename: apache-kafka-topic-api-openapi.yml
  format: yaml
  label: Apache Kafka Topic API
  slug: apache-kafka-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-kafka/openapi/apache-kafka-topic-api-openapi.yml
- filename: apache-kafka-asyncapi.yml
  format: yaml
  label: Apache Kafka Producer API
  slug: apache-kafka-producer-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/apache-kafka/asyncapi/apache-kafka-asyncapi.yml
- filename: apache-kafka-asyncapi.yml
  format: yaml
  label: Apache Kafka Consumer API
  slug: apache-kafka-consumer-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/apache-kafka/asyncapi/apache-kafka-asyncapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:root@apache.org"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: confluent.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: kafka.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  7 05:59:00 2027 GMT
  host: docs.confluent.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apache Kafka Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache Kafka, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache Kafka
provider_slug: apache-kafka
slug: apache-kafka-domain-security
source_filename: apache-kafka-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kafka.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.confluent.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 05:59:00 2027 GMT\n  hsts: false\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: confluent.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-kafka/security/apache-kafka-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache Kafka
- Distributed Systems
- Event Streaming
- Messaging
- Open Source
- Pub/Sub
- Real-Time
---
