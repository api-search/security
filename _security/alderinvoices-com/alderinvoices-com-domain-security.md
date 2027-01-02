---
api_specs:
- filename: alderinvoices-com-drafts-api-openapi.yml
  format: yaml
  label: Alder Drafts API
  slug: alderinvoices-com-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alderinvoices-com/openapi/alderinvoices-com-drafts-api-openapi.yml
- filename: alderinvoices-com-pdf-api-openapi.yml
  format: yaml
  label: Alder PDF API
  slug: alderinvoices-com-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alderinvoices-com/openapi/alderinvoices-com-pdf-api-openapi.yml
- filename: alderinvoices-com-template-drafts-api-openapi.yml
  format: yaml
  label: Alder Template Drafts API
  slug: alderinvoices-com-template-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alderinvoices-com/openapi/alderinvoices-com-template-drafts-api-openapi.yml
- filename: alderinvoices-com-templates-api-openapi.yml
  format: yaml
  label: Alder Templates API
  slug: alderinvoices-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alderinvoices-com/openapi/alderinvoices-com-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alderinvoices.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 00:04:32 2027 GMT
  host: alderinvoices.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Alder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Alder
provider_slug: alderinvoices-com
slug: alderinvoices-com-domain-security
source_filename: alderinvoices-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alderinvoices.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 00:04:32 2027 GMT\n  hsts: false\ndomains:\n- domain: alderinvoices.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alderinvoices-com/security/alderinvoices-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Invoices
- Finance
- PDF
- Free
- MCP
---
