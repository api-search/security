---
api_specs:
- filename: formeo-io-docs-api-openapi.yml
  format: yaml
  label: Formeo Docs API
  slug: formeo-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-docs-api-openapi.yml
- filename: formeo-io-document-records-api-openapi.yml
  format: yaml
  label: Formeo Document records API
  slug: formeo-io-document-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-document-records-api-openapi.yml
- filename: formeo-io-document-templates-api-openapi.yml
  format: yaml
  label: Formeo Document templates API
  slug: formeo-io-document-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-document-templates-api-openapi.yml
- filename: formeo-io-documents-api-openapi.yml
  format: yaml
  label: Formeo Documents API
  slug: formeo-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-documents-api-openapi.yml
- filename: formeo-io-forms-api-openapi.yml
  format: yaml
  label: Formeo Forms API
  slug: formeo-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-forms-api-openapi.yml
- filename: formeo-io-public-api-openapi.yml
  format: yaml
  label: Formeo Public API
  slug: formeo-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-public-api-openapi.yml
- filename: formeo-io-submissions-api-openapi.yml
  format: yaml
  label: Formeo Submissions API
  slug: formeo-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-submissions-api-openapi.yml
- filename: formeo-io-templates-api-openapi.yml
  format: yaml
  label: Formeo Templates API
  slug: formeo-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-templates-api-openapi.yml
- filename: formeo-io-webhooks-api-openapi.yml
  format: yaml
  label: Formeo Webhooks API
  slug: formeo-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: formeo.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 20 10:03:18 2027 GMT
  host: formeo.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Formeo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Formeo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Formeo
provider_slug: formeo-io
slug: formeo-io-domain-security
source_filename: formeo-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: formeo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 10:03:18 2027 GMT\n  hsts: false\ndomains:\n- domain: formeo.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/formeo-io/security/formeo-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Forms
- Form Builder
- E-Signature
- Documents
- Webhooks
- No-Code
- Developer Tools
---
