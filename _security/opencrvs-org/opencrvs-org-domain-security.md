---
api_specs:
- filename: opencrvs-org-attachments-api-openapi.yml
  format: yaml
  label: OpenCRVS Attachments API
  slug: opencrvs-org-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencrvs-org/openapi/opencrvs-org-attachments-api-openapi.yml
- filename: opencrvs-org-events-api-openapi.yml
  format: yaml
  label: OpenCRVS Events API
  slug: opencrvs-org-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencrvs-org/openapi/opencrvs-org-events-api-openapi.yml
- filename: opencrvs-org-integrations-api-openapi.yml
  format: yaml
  label: OpenCRVS Integrations API
  slug: opencrvs-org-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencrvs-org/openapi/opencrvs-org-integrations-api-openapi.yml
- filename: opencrvs-org-locations-api-openapi.yml
  format: yaml
  label: OpenCRVS Locations API
  slug: opencrvs-org-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencrvs-org/openapi/opencrvs-org-locations-api-openapi.yml
- filename: opencrvs-org-search-api-openapi.yml
  format: yaml
  label: OpenCRVS Search API
  slug: opencrvs-org-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencrvs-org/openapi/opencrvs-org-search-api-openapi.yml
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
  domain: opencrvs.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 12:53:43 2027 GMT
  host: www.opencrvs.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 05:11:32 2027 GMT
  host: documentation.opencrvs.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 27 22:30:17 2027 GMT
  host: api.opencrvs.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenCRVS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenCRVS, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: OpenCRVS
provider_slug: opencrvs-org
slug: opencrvs-org-domain-security
source_filename: opencrvs-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.opencrvs.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 12:53:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: documentation.opencrvs.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 05:11:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.opencrvs.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 22:30:17 2027 GMT\n  hsts: null\ndomains:\n- domain: opencrvs.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opencrvs-org/security/opencrvs-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Open Source
- Civil Registration
- Government
---
