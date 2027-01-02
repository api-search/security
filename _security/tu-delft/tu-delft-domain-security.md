---
api_specs:
- filename: tu-delft-account-api-openapi.yml
  format: yaml
  label: Delft University of Technology Account API
  slug: tu-delft-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tu-delft/openapi/tu-delft-account-api-openapi.yml
- filename: tu-delft-collections-api-openapi.yml
  format: yaml
  label: Delft University of Technology Collections API
  slug: tu-delft-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tu-delft/openapi/tu-delft-collections-api-openapi.yml
- filename: tu-delft-datasets-api-openapi.yml
  format: yaml
  label: Delft University of Technology Datasets API
  slug: tu-delft-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tu-delft/openapi/tu-delft-datasets-api-openapi.yml
- filename: tu-delft-reference-api-openapi.yml
  format: yaml
  label: Delft University of Technology Reference API
  slug: tu-delft-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tu-delft/openapi/tu-delft-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazontrust.com"
  - 0 issuemail "harica.gr"
  - 0 issuewild "harica.gr"
  - 0 iodef "mailto:abuse@tudelft.nl"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tudelft.nl
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 11 23:59:59 2027 GMT
  host: www.tudelft.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 14:33:36 2027 GMT
  host: login.tudelft.nl
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 12:53:18 2027 GMT
  host: research.tudelft.nl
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
name: Delft University of Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Delft University of Technology, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Delft University of Technology
provider_slug: tu-delft
slug: tu-delft-domain-security
source_filename: tu-delft-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tudelft.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: login.tudelft.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 14:33:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: research.tudelft.nl\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 12:53:18 2027 GMT\n  hsts: null\ndomains:\n- domain: tudelft.nl\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issuemail \"harica.gr\"\n  - 0 issuewild \"harica.gr\"\n  - 0 iodef \"mailto:abuse@tudelft.nl\"\n\
  \  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tu-delft/security/tu-delft-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Technical University
- Research Data
- Open Access
- Identity Federation
- Research Repository
- Research Computing
- 4TU.Federation
- Netherlands
- Europe
- Research
- Engineering
---
