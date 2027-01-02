---
api_specs:
- filename: praxikon-com-assessment-api-openapi.yml
  format: yaml
  label: Praxikon Assessment API
  slug: praxikon-com-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-assessment-api-openapi.yml
- filename: praxikon-com-changes-api-openapi.yml
  format: yaml
  label: Praxikon Changes API
  slug: praxikon-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-changes-api-openapi.yml
- filename: praxikon-com-corrections-api-openapi.yml
  format: yaml
  label: Praxikon Corrections API
  slug: praxikon-com-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-corrections-api-openapi.yml
- filename: praxikon-com-dataset-api-openapi.yml
  format: yaml
  label: Praxikon Dataset API
  slug: praxikon-com-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-dataset-api-openapi.yml
- filename: praxikon-com-diff-api-openapi.yml
  format: yaml
  label: Praxikon Diff API
  slug: praxikon-com-diff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-diff-api-openapi.yml
- filename: praxikon-com-enforcement-api-openapi.yml
  format: yaml
  label: Praxikon Enforcement API
  slug: praxikon-com-enforcement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-enforcement-api-openapi.yml
- filename: praxikon-com-entities-api-openapi.yml
  format: yaml
  label: Praxikon Entities API
  slug: praxikon-com-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-entities-api-openapi.yml
- filename: praxikon-com-impact-api-openapi.yml
  format: yaml
  label: Praxikon Impact API
  slug: praxikon-com-impact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-impact-api-openapi.yml
- filename: praxikon-com-manifest-api-openapi.yml
  format: yaml
  label: Praxikon Manifest API
  slug: praxikon-com-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-manifest-api-openapi.yml
- filename: praxikon-com-obligations-api-openapi.yml
  format: yaml
  label: Praxikon Obligations API
  slug: praxikon-com-obligations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-obligations-api-openapi.yml
- filename: praxikon-com-search-api-openapi.yml
  format: yaml
  label: Praxikon Search API
  slug: praxikon-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: praxikon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 01:32:34 2027 GMT
  host: praxikon.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 01:32:54 2027 GMT
  host: www.praxikon.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Praxikon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Praxikon, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Praxikon
provider_slug: praxikon-com
slug: praxikon-com-domain-security
source_filename: praxikon-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: praxikon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:32:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.praxikon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:32:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: praxikon.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/praxikon-com/security/praxikon-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Privacy
- Compliance
- Consulting
- Netherlands
---
