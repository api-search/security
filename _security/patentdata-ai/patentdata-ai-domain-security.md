---
api_specs:
- filename: patentdata-ai-billing-api-openapi.yml
  format: yaml
  label: Patent Data Billing API
  slug: patentdata-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-billing-api-openapi.yml
- filename: patentdata-ai-meta-api-openapi.yml
  format: yaml
  label: Patent Data Meta API
  slug: patentdata-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-meta-api-openapi.yml
- filename: patentdata-ai-monitors-api-openapi.yml
  format: yaml
  label: Patent Data Monitors API
  slug: patentdata-ai-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-monitors-api-openapi.yml
- filename: patentdata-ai-patent-status-api-openapi.yml
  format: yaml
  label: Patent Data patent status API
  slug: patentdata-ai-patent-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-patent-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: patentdata.ai
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun  9 03:29:19 2027 GMT
  host: patentdata.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.patentdata.ai
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Patent Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Patent Data, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Patent Data
provider_slug: patentdata-ai
slug: patentdata-ai-domain-security
source_filename: patentdata-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: patentdata.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 03:29:19 2027 GMT\n  hsts: false\n- host: api.patentdata.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: patentdata.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/patentdata-ai/security/patentdata-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Patents
- Data
- Artificial Intelligence
- US
- Technology
---
