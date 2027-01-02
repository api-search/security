---
api_specs:
- filename: unsw-sydney-core-api-openapi.yml
  format: yaml
  label: University of New South Wales Core API
  slug: unsw-sydney-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsw-sydney/openapi/unsw-sydney-core-api-openapi.yml
- filename: unsw-sydney-discover-api-openapi.yml
  format: yaml
  label: University of New South Wales Discover API
  slug: unsw-sydney-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsw-sydney/openapi/unsw-sydney-discover-api-openapi.yml
- filename: unsw-sydney-oai-pmh-api-openapi.yml
  format: yaml
  label: University of New South Wales Oai Pmh API
  slug: unsw-sydney-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsw-sydney/openapi/unsw-sydney-oai-pmh-api-openapi.yml
- filename: unsw-sydney-root-api-openapi.yml
  format: yaml
  label: University of New South Wales Root API
  slug: unsw-sydney-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsw-sydney/openapi/unsw-sydney-root-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unsw.edu.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - miro
  - stripe
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aaf.edu.au
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jan 31 23:59:59 2027 GMT
  host: www.unsw.edu.au
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 23:36:07 2027 GMT
  host: aaf.edu.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 11 10:07:04 2027 GMT
  host: aaf.unsw.edu.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of New South Wales Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of New South Wales, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: University of New South Wales
provider_slug: unsw-sydney
slug: unsw-sydney-domain-security
source_filename: unsw-sydney-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unsw.edu.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: aaf.edu.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:36:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: aaf.unsw.edu.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 10:07:04 2027 GMT\n  hsts: null\ndomains:\n- domain: unsw.edu.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx:\
  \ 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: aaf.edu.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unsw-sydney/security/unsw-sydney-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Research
- Australia
- Group of Eight
- Sydney
- Research Repository
- Identity Federation
- Course Catalog
- Library
- Open Repository
---
