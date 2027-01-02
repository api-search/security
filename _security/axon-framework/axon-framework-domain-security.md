---
api_specs:
- filename: axon-framework-applications-api-openapi.yml
  format: yaml
  label: Axon Framework Applications API
  slug: axon-framework-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axon-framework/openapi/axon-framework-applications-api-openapi.yml
- filename: axon-framework-cluster-api-openapi.yml
  format: yaml
  label: Axon Framework Cluster API
  slug: axon-framework-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axon-framework/openapi/axon-framework-cluster-api-openapi.yml
- filename: axon-framework-commands-api-openapi.yml
  format: yaml
  label: Axon Framework Commands API
  slug: axon-framework-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axon-framework/openapi/axon-framework-commands-api-openapi.yml
- filename: axon-framework-contexts-api-openapi.yml
  format: yaml
  label: Axon Framework Contexts API
  slug: axon-framework-contexts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axon-framework/openapi/axon-framework-contexts-api-openapi.yml
- filename: axon-framework-event-processors-api-openapi.yml
  format: yaml
  label: Axon Framework Event Processors API
  slug: axon-framework-event-processors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axon-framework/openapi/axon-framework-event-processors-api-openapi.yml
- filename: axon-framework-events-api-openapi.yml
  format: yaml
  label: Axon Framework Events API
  slug: axon-framework-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axon-framework/openapi/axon-framework-events-api-openapi.yml
- filename: axon-framework-queries-api-openapi.yml
  format: yaml
  label: Axon Framework Queries API
  slug: axon-framework-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axon-framework/openapi/axon-framework-queries-api-openapi.yml
- filename: axon-framework-snapshots-api-openapi.yml
  format: yaml
  label: Axon Framework Snapshots API
  slug: axon-framework-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axon-framework/openapi/axon-framework-snapshots-api-openapi.yml
- filename: axon-framework-users-api-openapi.yml
  format: yaml
  label: Axon Framework Users API
  slug: axon-framework-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axon-framework/openapi/axon-framework-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: axoniq.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: www.axoniq.io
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
name: Axon Framework Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Axon Framework, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Axon Framework
provider_slug: axon-framework
slug: axon-framework-domain-security
source_filename: axon-framework-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.axoniq.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: axoniq.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/axon-framework/security/axon-framework-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- CQRS
- Event Sourcing
- Event-Driven
- Java
- Messaging
- Microservices
---
