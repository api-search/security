---
api_specs:
- filename: meddra-dataimpact-api-openapi.yml
  format: yaml
  label: Meddra Data Impact API
  slug: meddra-dataimpact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-dataimpact-api-openapi.yml
- filename: meddra-details-api-openapi.yml
  format: yaml
  label: Meddra Details API
  slug: meddra-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-details-api-openapi.yml
- filename: meddra-download-api-openapi.yml
  format: yaml
  label: Meddra Download API
  slug: meddra-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-download-api-openapi.yml
- filename: meddra-export-api-openapi.yml
  format: yaml
  label: Meddra Export API
  slug: meddra-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-export-api-openapi.yml
- filename: meddra-gettop-api-openapi.yml
  format: yaml
  label: Meddra Get Top API
  slug: meddra-gettop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-gettop-api-openapi.yml
- filename: meddra-hierarchy-api-openapi.yml
  format: yaml
  label: Meddra Hierarchy API
  slug: meddra-hierarchy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-hierarchy-api-openapi.yml
- filename: meddra-history-api-openapi.yml
  format: yaml
  label: Meddra History API
  slug: meddra-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-history-api-openapi.yml
- filename: meddra-language-api-openapi.yml
  format: yaml
  label: Meddra Language API
  slug: meddra-language-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-language-api-openapi.yml
- filename: meddra-release-api-openapi.yml
  format: yaml
  label: Meddra Release API
  slug: meddra-release-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-release-api-openapi.yml
- filename: meddra-search-api-openapi.yml
  format: yaml
  label: Meddra Search API
  slug: meddra-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-search-api-openapi.yml
- filename: meddra-smq-api-openapi.yml
  format: yaml
  label: Meddra SMQ API
  slug: meddra-smq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-smq-api-openapi.yml
- filename: meddra-status-api-openapi.yml
  format: yaml
  label: Meddra Status API
  slug: meddra-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-status-api-openapi.yml
- filename: meddra-svalidation-api-openapi.yml
  format: yaml
  label: Meddra S Validation API
  slug: meddra-svalidation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-svalidation-api-openapi.yml
- filename: meddra-type-api-openapi.yml
  format: yaml
  label: Meddra Type API
  slug: meddra-type-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-type-api-openapi.yml
- filename: meddra-versionr-api-openapi.yml
  format: yaml
  label: Meddra Version R API
  slug: meddra-versionr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meddra/openapi/meddra-versionr-api-openapi.yml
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
  domain: meddra.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: May 27 13:41:13 2027 GMT
  host: www.meddra.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 13:41:13 2027 GMT
  host: mapisbx.meddra.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Meddra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Meddra, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Meddra
provider_slug: meddra
slug: meddra-domain-security
source_filename: meddra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.meddra.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 13:41:13 2027 GMT\n  hsts: false\n- host: mapisbx.meddra.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 13:41:13 2027 GMT\n  hsts: null\ndomains:\n- domain: meddra.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meddra/security/meddra-domain-security.yml
summary_line: TLSv1.3
tags:
- Medical Terminology
- Pharmacovigilance
- Drug Safety
- Adverse Events
- Regulatory
- Clinical Trials
- Healthcare
- Life Sciences
- Standards
- Ontology
---
