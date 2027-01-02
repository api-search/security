---
api_specs:
- filename: university-of-leeds-facets-api-openapi.yml
  format: yaml
  label: University of Leeds Facets API
  slug: university-of-leeds-facets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-leeds/openapi/university-of-leeds-facets-api-openapi.yml
- filename: university-of-leeds-iiif-image-api-openapi.yml
  format: yaml
  label: University of Leeds IIIF Image API
  slug: university-of-leeds-iiif-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-leeds/openapi/university-of-leeds-iiif-image-api-openapi.yml
- filename: university-of-leeds-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Leeds OAI PMH API
  slug: university-of-leeds-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-leeds/openapi/university-of-leeds-oai-pmh-api-openapi.yml
- filename: university-of-leeds-spaces-api-openapi.yml
  format: yaml
  label: University of Leeds Spaces API
  slug: university-of-leeds-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-leeds/openapi/university-of-leeds-spaces-api-openapi.yml
- filename: university-of-leeds-open-search-api-openapi.yml
  format: yaml
  label: University of Leeds Open Search API
  slug: university-of-leeds-open-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-leeds/openapi/university-of-leeds-open-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: leeds.ac.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: exlibrisgroup.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun 15 00:25:47 2027 GMT
  host: www.leeds.ac.uk
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: leeds.primo.exlibrisgroup.com
  hsts: true
  hsts_max_age: 1209600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  8 23:59:59 2027 GMT
  host: eprints.whiterose.ac.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Leeds Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Leeds, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: University of Leeds
provider_slug: university-of-leeds
slug: university-of-leeds-domain-security
source_filename: university-of-leeds-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.leeds.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 15 00:25:47 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: leeds.primo.exlibrisgroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 1209600\n- host: eprints.whiterose.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: leeds.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: exlibrisgroup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-leeds/security/university-of-leeds-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- United Kingdom
- Russell Group
- Research Data
- Research Repository
- Library
- Open Data
- OAI-PMH
- IIIF
- Research Computing
- Digital Collections
---
