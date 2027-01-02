---
api_specs:
- filename: university-of-york-iiif-image-api-openapi.yml
  format: yaml
  label: University of York IIIF Image API
  slug: university-of-york-iiif-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-york/openapi/university-of-york-iiif-image-api-openapi.yml
- filename: university-of-york-iiif-presentation-api-openapi.yml
  format: yaml
  label: University of York IIIF Presentation API
  slug: university-of-york-iiif-presentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-york/openapi/university-of-york-iiif-presentation-api-openapi.yml
- filename: university-of-york-oai-pmh-api-openapi.yml
  format: yaml
  label: University of York OAI PMH API
  slug: university-of-york-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-york/openapi/university-of-york-oai-pmh-api-openapi.yml
- filename: university-of-york-search-api-openapi.yml
  format: yaml
  label: University of York Search API
  slug: university-of-york-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-york/openapi/university-of-york-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuemail "pki.goog"
  - 0 issue "awstrust.com"
  - 0 issuevmc ";"
  - 0 iodef "mailto:cert@york.ac.uk"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: york.ac.uk
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - twilio
hosts:
- cert_expires: Mar  2 00:46:57 2027 GMT
  host: www.york.ac.uk
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 21:54:42 2027 GMT
  host: shib.york.ac.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 03:49:39 2027 GMT
  host: pure.york.ac.uk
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
name: University of York Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of York, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: University of York
provider_slug: university-of-york
slug: university-of-york-domain-security
source_filename: university-of-york-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.york.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 00:46:57 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: shib.york.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 21:54:42 2027 GMT\n  hsts: false\n- host: pure.york.ac.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 03:49:39 2027 GMT\n  hsts: null\ndomains:\n- domain: york.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuemail \"pki.goog\"\n  - 0 issue \"awstrust.com\"\n  - 0 issuevmc \";\"\n  - 0 iodef \"mailto:cert@york.ac.uk\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - atlassian\n  - docusign\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-york/security/university-of-york-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- United Kingdom
- Russell Group
- Digital Collections
- Cultural Heritage
- Archives
- IIIF
- Research Data
- Open Access
- OAI-PMH
- Identity Federation
- Library
- Research Computing
---
