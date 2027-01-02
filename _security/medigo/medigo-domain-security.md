---
api_specs:
- filename: medigo-attachments-api-openapi.yml
  format: yaml
  label: Medigo Attachments API
  slug: medigo-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medigo/openapi/medigo-attachments-api-openapi.yml
- filename: medigo-inquiries-api-openapi.yml
  format: yaml
  label: Medigo Inquiries API
  slug: medigo-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medigo/openapi/medigo-inquiries-api-openapi.yml
- filename: medigo-search-api-openapi.yml
  format: yaml
  label: Medigo Search API
  slug: medigo-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medigo/openapi/medigo-search-api-openapi.yml
- filename: medigo-second-opinions-api-openapi.yml
  format: yaml
  label: Medigo Second Opinions API
  slug: medigo-second-opinions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medigo/openapi/medigo-second-opinions-api-openapi.yml
- filename: medigo-tpa-api-openapi.yml
  format: yaml
  label: Medigo Tpa API
  slug: medigo-tpa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medigo/openapi/medigo-tpa-api-openapi.yml
- filename: medigo-webhooks-api-openapi.yml
  format: yaml
  label: Medigo Webhooks API
  slug: medigo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medigo/openapi/medigo-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: medigo.com
  mta_sts: true
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - microsoft
hosts:
- cert_expires: Mar 14 06:46:08 2027 GMT
  host: www.medigo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: api.medigo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Medigo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Medigo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Medigo
provider_slug: medigo
slug: medigo-domain-security
source_filename: medigo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.medigo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 06:46:08 2027 GMT\n  hsts: null\n- host: api.medigo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: medigo.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/medigo/security/medigo-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Consumer
- Healthcare
- Insurance
- Third-Party Administrator
- Claims
- Cost Containment
- Second Medical Opinion
- Medical Travel
- Health Insurance
---
