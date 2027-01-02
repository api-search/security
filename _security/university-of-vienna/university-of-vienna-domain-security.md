---
api_specs:
- filename: university-of-vienna-directory-api-openapi.yml
  format: yaml
  label: PHAIDRA directory API (University of Vienna)
  slug: university-of-vienna-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-vienna/openapi/university-of-vienna-directory-api-openapi.yml
- filename: university-of-vienna-imageserver-api-openapi.yml
  format: yaml
  label: PHAIDRA imageserver API (University of Vienna)
  slug: university-of-vienna-imageserver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-vienna/openapi/university-of-vienna-imageserver-api-openapi.yml
- filename: university-of-vienna-lists-api-openapi.yml
  format: yaml
  label: PHAIDRA lists API (University of Vienna)
  slug: university-of-vienna-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-vienna/openapi/university-of-vienna-lists-api-openapi.yml
- filename: university-of-vienna-misc-api-openapi.yml
  format: yaml
  label: PHAIDRA misc API (University of Vienna)
  slug: university-of-vienna-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-vienna/openapi/university-of-vienna-misc-api-openapi.yml
- filename: university-of-vienna-oai-pmh-api-openapi.yml
  format: yaml
  label: PHAIDRA oai-pmh API (University of Vienna)
  slug: university-of-vienna-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-vienna/openapi/university-of-vienna-oai-pmh-api-openapi.yml
- filename: university-of-vienna-object-advanced-api-openapi.yml
  format: yaml
  label: PHAIDRA object-advanced API (University of Vienna)
  slug: university-of-vienna-object-advanced-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-vienna/openapi/university-of-vienna-object-advanced-api-openapi.yml
- filename: university-of-vienna-object-basics-api-openapi.yml
  format: yaml
  label: PHAIDRA object-basics API (University of Vienna)
  slug: university-of-vienna-object-basics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-vienna/openapi/university-of-vienna-object-basics-api-openapi.yml
- filename: university-of-vienna-relationships-api-openapi.yml
  format: yaml
  label: PHAIDRA relationships API (University of Vienna)
  slug: university-of-vienna-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-vienna/openapi/university-of-vienna-relationships-api-openapi.yml
- filename: university-of-vienna-search-api-openapi.yml
  format: yaml
  label: PHAIDRA search API (University of Vienna)
  slug: university-of-vienna-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-vienna/openapi/university-of-vienna-search-api-openapi.yml
- filename: university-of-vienna-session-api-openapi.yml
  format: yaml
  label: PHAIDRA session API (University of Vienna)
  slug: university-of-vienna-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-vienna/openapi/university-of-vienna-session-api-openapi.yml
- filename: university-of-vienna-stats-api-openapi.yml
  format: yaml
  label: PHAIDRA stats API (University of Vienna)
  slug: university-of-vienna-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-vienna/openapi/university-of-vienna-stats-api-openapi.yml
- filename: university-of-vienna-templates-api-openapi.yml
  format: yaml
  label: PHAIDRA templates API (University of Vienna)
  slug: university-of-vienna-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-vienna/openapi/university-of-vienna-templates-api-openapi.yml
- filename: university-of-vienna-vocabularies-api-openapi.yml
  format: yaml
  label: PHAIDRA vocabularies API (University of Vienna)
  slug: university-of-vienna-vocabularies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-vienna/openapi/university-of-vienna-vocabularies-api-openapi.yml
- filename: university-of-vienna-data-stream-api-openapi.yml
  format: yaml
  label: University of Vienna Data Stream API
  slug: university-of-vienna-data-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-vienna/openapi/university-of-vienna-data-stream-api-openapi.yml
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
  domain: univie.ac.at
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - apple
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: phaidra.org
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 28 02:05:29 2027 GMT
  host: www.univie.ac.at
  hsts: true
  hsts_max_age: 600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 14:00:58 2027 GMT
  host: phaidra.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 27 07:08:30 2027 GMT
  host: phaidra.univie.ac.at
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Vienna Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Vienna, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: University of Vienna
provider_slug: university-of-vienna
slug: university-of-vienna-domain-security
source_filename: university-of-vienna-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.univie.ac.at\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 02:05:29 2027 GMT\n  hsts: true\n  hsts_max_age: 600\n- host: phaidra.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:00:58 2027 GMT\n  hsts: false\n- host: phaidra.univie.ac.at\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 07:08:30 2027 GMT\n  hsts: false\ndomains:\n- domain: univie.ac.at\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: phaidra.org\n  dnssec: false\n  caa:\
  \ []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-vienna/security/university-of-vienna-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Public Research University
- Austria
- Europe
- Research
- Research Data
- Repository
- Open Source
- Digital Preservation
- Identity Federation
- OAI-PMH
- Library
- Course Catalog
---
