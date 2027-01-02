---
api_specs:
- filename: quix-asyncapi.yml
  format: yaml
  label: Quix Streaming Reader API (Real-time)
  slug: streaming-reader-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/quix/asyncapi/quix-asyncapi.yml
- filename: quix-definitions-api-openapi.yml
  format: yaml
  label: Quix Definitions API
  slug: quix-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quix/openapi/quix-definitions-api-openapi.yml
- filename: quix-deployments-api-openapi.yml
  format: yaml
  label: Quix Deployments API
  slug: quix-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quix/openapi/quix-deployments-api-openapi.yml
- filename: quix-event-data-api-openapi.yml
  format: yaml
  label: Quix Event Data API
  slug: quix-event-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quix/openapi/quix-event-data-api-openapi.yml
- filename: quix-parameter-data-api-openapi.yml
  format: yaml
  label: Quix Parameter Data API
  slug: quix-parameter-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quix/openapi/quix-parameter-data-api-openapi.yml
- filename: quix-streams-api-openapi.yml
  format: yaml
  label: Quix Streams API
  slug: quix-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quix/openapi/quix-streams-api-openapi.yml
- filename: quix-topics-api-openapi.yml
  format: yaml
  label: Quix Topics API
  slug: quix-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quix/openapi/quix-topics-api-openapi.yml
- filename: quix-workspaces-api-openapi.yml
  format: yaml
  label: Quix Workspaces API
  slug: quix-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quix/openapi/quix-workspaces-api-openapi.yml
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
  domain: quix.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: May 28 12:07:05 2027 GMT
  host: quix.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: portal-api.platform.quix.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Quix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quix, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Quix
provider_slug: quix
slug: quix-domain-security
source_filename: quix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quix.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 12:07:05 2027 GMT\n  hsts: false\n- host: portal-api.platform.quix.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: quix.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quix/security/quix-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Stream Processing
- Real-Time
- Kafka
- Python
- Streaming Data
---
