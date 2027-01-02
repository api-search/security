---
api_specs:
- filename: publicaml-org-attestation-api-openapi.yml
  format: yaml
  label: PublicAML Attestation API
  slug: publicaml-org-attestation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-attestation-api-openapi.yml
- filename: publicaml-org-entities-api-openapi.yml
  format: yaml
  label: PublicAML Entities API
  slug: publicaml-org-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-entities-api-openapi.yml
- filename: publicaml-org-graph-api-openapi.yml
  format: yaml
  label: PublicAML Graph API
  slug: publicaml-org-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-graph-api-openapi.yml
- filename: publicaml-org-incidents-api-openapi.yml
  format: yaml
  label: PublicAML Incidents API
  slug: publicaml-org-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-incidents-api-openapi.yml
- filename: publicaml-org-reference-api-openapi.yml
  format: yaml
  label: PublicAML Reference API
  slug: publicaml-org-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-reference-api-openapi.yml
- filename: publicaml-org-screening-api-openapi.yml
  format: yaml
  label: PublicAML Screening API
  slug: publicaml-org-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-screening-api-openapi.yml
- filename: publicaml-org-service-api-openapi.yml
  format: yaml
  label: PublicAML Service API
  slug: publicaml-org-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-service-api-openapi.yml
- filename: publicaml-org-tracing-api-openapi.yml
  format: yaml
  label: PublicAML Tracing API
  slug: publicaml-org-tracing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-tracing-api-openapi.yml
- filename: publicaml-org-webhooks-api-openapi.yml
  format: yaml
  label: PublicAML Webhooks API
  slug: publicaml-org-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-webhooks-api-openapi.yml
- filename: publicaml-org-write-api-openapi.yml
  format: yaml
  label: PublicAML Write API
  slug: publicaml-org-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-write-api-openapi.yml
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
  domain: publicaml.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 20:43:53 2027 GMT
  host: publicaml.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 20:43:53 2027 GMT
  host: intelapi.publicaml.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PublicAML Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PublicAML, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PublicAML
provider_slug: publicaml-org
slug: publicaml-org-domain-security
source_filename: publicaml-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: publicaml.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 20:43:53 2027 GMT\n  hsts: false\n- host: intelapi.publicaml.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 20:43:53 2027 GMT\n  hsts: false\ndomains:\n- domain: publicaml.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/publicaml-org/security/publicaml-org-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cryptocurrency
- AML
- Transaction Monitoring
- Non-Profit
- Screening
---
