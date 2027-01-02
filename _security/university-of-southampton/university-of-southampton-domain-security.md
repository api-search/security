---
api_specs:
- filename: university-of-southampton-catalogue-api-openapi.yml
  format: yaml
  label: University of Southampton Catalogue API
  slug: university-of-southampton-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-southampton/openapi/university-of-southampton-catalogue-api-openapi.yml
- filename: university-of-southampton-datasets-api-openapi.yml
  format: yaml
  label: University of Southampton Datasets API
  slug: university-of-southampton-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-southampton/openapi/university-of-southampton-datasets-api-openapi.yml
- filename: university-of-southampton-eprints-api-openapi.yml
  format: yaml
  label: University of Southampton Eprints API
  slug: university-of-southampton-eprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-southampton/openapi/university-of-southampton-eprints-api-openapi.yml
- filename: university-of-southampton-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Southampton OAI PMH API
  slug: university-of-southampton-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-southampton/openapi/university-of-southampton-oai-pmh-api-openapi.yml
- filename: university-of-southampton-resources-api-openapi.yml
  format: yaml
  label: University of Southampton Resources API
  slug: university-of-southampton-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-southampton/openapi/university-of-southampton-resources-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: southampton.ac.uk
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa:
  - 0 iodef "mailto:information.security@jisc.ac.uk"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ukfederation.org.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: www.southampton.ac.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: mdq.ukfederation.org.uk
  https: false
  https_record:
    present: false
- cert_expires: Mar  1 19:23:56 2027 GMT
  host: pure.soton.ac.uk
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Southampton Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Southampton, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: University of Southampton
provider_slug: university-of-southampton
slug: university-of-southampton-domain-security
source_filename: university-of-southampton-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.southampton.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mdq.ukfederation.org.uk\n  https_record:\n    present: false\n  https: false\n- host: pure.soton.ac.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 19:23:56 2027 GMT\n  hsts: null\ndomains:\n- domain: southampton.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ ukfederation.org.uk\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:information.security@jisc.ac.uk\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-southampton/security/university-of-southampton-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Russell Group
- United Kingdom
- Open Data
- Linked Data
- Research Repository
- Identity Federation
- OAI-PMH
- Research
- Course Catalog
---
