---
api_specs:
- filename: eventmesh-messaging.yml
  format: yaml
  label: Apache EventMesh Messaging API
  slug: eventmesh-messaging-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/apache-event-mesh/asyncapi/eventmesh-messaging.yml
- filename: apache-event-mesh-client-api-openapi.yml
  format: yaml
  label: Apache EventMesh Client API
  slug: apache-event-mesh-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-event-mesh/openapi/apache-event-mesh-client-api-openapi.yml
- filename: apache-event-mesh-event-api-openapi.yml
  format: yaml
  label: Apache EventMesh Event API
  slug: apache-event-mesh-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-event-mesh/openapi/apache-event-mesh-event-api-openapi.yml
- filename: apache-event-mesh-monitoring-api-openapi.yml
  format: yaml
  label: Apache EventMesh Monitoring API
  slug: apache-event-mesh-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-event-mesh/openapi/apache-event-mesh-monitoring-api-openapi.yml
- filename: apache-event-mesh-registry-api-openapi.yml
  format: yaml
  label: Apache EventMesh Registry API
  slug: apache-event-mesh-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-event-mesh/openapi/apache-event-mesh-registry-api-openapi.yml
- filename: apache-event-mesh-subscription-api-openapi.yml
  format: yaml
  label: Apache EventMesh Subscription API
  slug: apache-event-mesh-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-event-mesh/openapi/apache-event-mesh-subscription-api-openapi.yml
- filename: apache-event-mesh-topic-api-openapi.yml
  format: yaml
  label: Apache EventMesh Topic API
  slug: apache-event-mesh-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-event-mesh/openapi/apache-event-mesh-topic-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:root@apache.org"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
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
hosts:
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: www.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: eventmesh.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apache EventMesh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache EventMesh, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache EventMesh
provider_slug: apache-event-mesh
slug: apache-event-mesh-domain-security
source_filename: apache-event-mesh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: eventmesh.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-event-mesh/security/apache-event-mesh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache
- CloudEvents
- Event-Driven
- Messaging
- Open Source
- Pub/Sub
- Serverless
---
