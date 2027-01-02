---
api_specs:
- filename: biolevate-agent-api-openapi.yml
  format: yaml
  label: Biolevate Agent API
  slug: biolevate-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biolevate/openapi/biolevate-agent-api-openapi.yml
- filename: biolevate-collections-api-openapi.yml
  format: yaml
  label: Biolevate Collections API
  slug: biolevate-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biolevate/openapi/biolevate-collections-api-openapi.yml
- filename: biolevate-extraction-api-openapi.yml
  format: yaml
  label: Biolevate Extraction API
  slug: biolevate-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biolevate/openapi/biolevate-extraction-api-openapi.yml
- filename: biolevate-files-api-openapi.yml
  format: yaml
  label: Biolevate Files API
  slug: biolevate-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biolevate/openapi/biolevate-files-api-openapi.yml
- filename: biolevate-find-similar-files-api-openapi.yml
  format: yaml
  label: Biolevate Find similar files API
  slug: biolevate-find-similar-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biolevate/openapi/biolevate-find-similar-files-api-openapi.yml
- filename: biolevate-multi-dimensional-extraction-api-openapi.yml
  format: yaml
  label: Biolevate Multi-Dimensional Extraction API
  slug: biolevate-multi-dimensional-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biolevate/openapi/biolevate-multi-dimensional-extraction-api-openapi.yml
- filename: biolevate-provider-items-api-openapi.yml
  format: yaml
  label: Biolevate Provider Items API
  slug: biolevate-provider-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biolevate/openapi/biolevate-provider-items-api-openapi.yml
- filename: biolevate-providers-api-openapi.yml
  format: yaml
  label: Biolevate Providers API
  slug: biolevate-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biolevate/openapi/biolevate-providers-api-openapi.yml
- filename: biolevate-question-answering-api-openapi.yml
  format: yaml
  label: Biolevate Question Answering API
  slug: biolevate-question-answering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biolevate/openapi/biolevate-question-answering-api-openapi.yml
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
  domain: biolevate.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: biolevatecloud.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 14:01:08 2027 GMT
  host: www.biolevate.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 08:30:08 2027 GMT
  host: api-docs.biolevatecloud.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Biolevate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Biolevate, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Biolevate
provider_slug: biolevate
slug: biolevate-domain-security
source_filename: biolevate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.biolevate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 14:01:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.biolevatecloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 08:30:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: biolevate.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - apple\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: biolevatecloud.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n \
  \ tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/biolevate/security/biolevate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Life Sciences
- Regulatory Affairs
- Document Intelligence
- Knowledge Management
- Pharmaceuticals
- Machine Learning
---
