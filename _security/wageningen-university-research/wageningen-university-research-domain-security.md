---
api_specs:
- filename: wageningen-university-research-altitude-api-openapi.yml
  format: yaml
  label: Wageningen University & Research Altitude API
  slug: wageningen-university-research-altitude-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wageningen-university-research/openapi/wageningen-university-research-altitude-api-openapi.yml
- filename: wageningen-university-research-kpi-api-openapi.yml
  format: yaml
  label: Wageningen University & Research KPI API
  slug: wageningen-university-research-kpi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wageningen-university-research/openapi/wageningen-university-research-kpi-api-openapi.yml
- filename: wageningen-university-research-raster-api-openapi.yml
  format: yaml
  label: Wageningen University & Research Raster API
  slug: wageningen-university-research-raster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wageningen-university-research/openapi/wageningen-university-research-raster-api-openapi.yml
- filename: wageningen-university-research-oai-pmh-api-openapi.yml
  format: yaml
  label: Wageningen University & Research OAI PMH API
  slug: wageningen-university-research-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wageningen-university-research/openapi/wageningen-university-research-oai-pmh-api-openapi.yml
- filename: wageningen-university-research-retrieve-api-openapi.yml
  format: yaml
  label: Wageningen University & Research Retrieve API
  slug: wageningen-university-research-retrieve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wageningen-university-research/openapi/wageningen-university-research-retrieve-api-openapi.yml
- filename: wageningen-university-research-return-api-openapi.yml
  format: yaml
  label: Wageningen University & Research Return API
  slug: wageningen-university-research-return-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wageningen-university-research/openapi/wageningen-university-research-return-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "godaddy.com"
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  - 0 iodef "mailto:servicedesk.it@wur.nl"
  - 0 issue "awstrust.com"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: wur.nl
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - docusign
  - facebook
  - google
  - miro
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: azure-api.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 06:14:53 2027 GMT
  host: www.wur.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 04:43:52 2027 GMT
  host: euw-apim-fism-001-p.developer.azure-api.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:32:21 2027 GMT
  host: agrodatacube.wur.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wageningen University & Research Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wageningen University & Research, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Wageningen University & Research
provider_slug: wageningen-university-research
slug: wageningen-university-research-domain-security
source_filename: wageningen-university-research-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wur.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 06:14:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: euw-apim-fism-001-p.developer.azure-api.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 04:43:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: agrodatacube.wur.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:32:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wur.nl\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 iodef \"mailto:servicedesk.it@wur.nl\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: azure-api.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wageningen-university-research/security/wageningen-university-research-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Research
- Research Data
- Agriculture
- Agrifood
- Geospatial
- Library
- Open Data
- Identity Federation
- Netherlands
---
