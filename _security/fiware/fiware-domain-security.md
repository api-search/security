---
api_specs:
- filename: fiware-api-entry-point-api-openapi.yml
  format: yaml
  label: FIWARE API Entry Point API
  slug: fiware-api-entry-point-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiware/openapi/fiware-api-entry-point-api-openapi.yml
- filename: fiware-attribute-value-api-openapi.yml
  format: yaml
  label: FIWARE Attribute Value API
  slug: fiware-attribute-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiware/openapi/fiware-attribute-value-api-openapi.yml
- filename: fiware-attributes-api-openapi.yml
  format: yaml
  label: FIWARE Attributes API
  slug: fiware-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiware/openapi/fiware-attributes-api-openapi.yml
- filename: fiware-batch-operations-api-openapi.yml
  format: yaml
  label: FIWARE Batch Operations API
  slug: fiware-batch-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiware/openapi/fiware-batch-operations-api-openapi.yml
- filename: fiware-context-information-api-openapi.yml
  format: yaml
  label: FIWARE Context Information API
  slug: fiware-context-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiware/openapi/fiware-context-information-api-openapi.yml
- filename: fiware-context-sources-api-openapi.yml
  format: yaml
  label: FIWARE Context Sources API
  slug: fiware-context-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiware/openapi/fiware-context-sources-api-openapi.yml
- filename: fiware-context-subscription-api-openapi.yml
  format: yaml
  label: FIWARE Context Subscription API
  slug: fiware-context-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiware/openapi/fiware-context-subscription-api-openapi.yml
- filename: fiware-entities-api-openapi.yml
  format: yaml
  label: FIWARE Entities API
  slug: fiware-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiware/openapi/fiware-entities-api-openapi.yml
- filename: fiware-registrations-api-openapi.yml
  format: yaml
  label: FIWARE Registrations API
  slug: fiware-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiware/openapi/fiware-registrations-api-openapi.yml
- filename: fiware-subscriptions-api-openapi.yml
  format: yaml
  label: FIWARE Subscriptions API
  slug: fiware-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiware/openapi/fiware-subscriptions-api-openapi.yml
- filename: fiware-temporal-evolution-api-openapi.yml
  format: yaml
  label: FIWARE Temporal Evolution API
  slug: fiware-temporal-evolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiware/openapi/fiware-temporal-evolution-api-openapi.yml
- filename: fiware-types-api-openapi.yml
  format: yaml
  label: FIWARE Types API
  slug: fiware-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiware/openapi/fiware-types-api-openapi.yml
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
  domain: fiware.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 00:13:48 2027 GMT
  host: www.fiware.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: orion.lab.fiware.org
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FIWARE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FIWARE, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FIWARE
provider_slug: fiware
slug: fiware-domain-security
source_filename: fiware-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fiware.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 00:13:48 2027 GMT\n  hsts: false\n- host: orion.lab.fiware.org\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: fiware.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fiware/security/fiware-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Context Information
- Devices
- IoT
- Linked Data
- NGSI
- Smart Cities
- Standards
---
