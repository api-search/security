---
api_specs:
- filename: shootproof-clients-api-openapi.yml
  format: yaml
  label: ShootProof Clients API
  slug: shootproof-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shootproof/openapi/shootproof-clients-api-openapi.yml
- filename: shootproof-contracts-api-openapi.yml
  format: yaml
  label: ShootProof Contracts API
  slug: shootproof-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shootproof/openapi/shootproof-contracts-api-openapi.yml
- filename: shootproof-events-galleries-api-openapi.yml
  format: yaml
  label: ShootProof Events & Galleries API
  slug: shootproof-events-galleries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shootproof/openapi/shootproof-events-galleries-api-openapi.yml
- filename: shootproof-orders-api-openapi.yml
  format: yaml
  label: ShootProof Orders API
  slug: shootproof-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shootproof/openapi/shootproof-orders-api-openapi.yml
- filename: shootproof-photos-api-openapi.yml
  format: yaml
  label: ShootProof Photos API
  slug: shootproof-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shootproof/openapi/shootproof-photos-api-openapi.yml
- filename: shootproof-service-description-api-openapi.yml
  format: yaml
  label: ShootProof Service Description API
  slug: shootproof-service-description-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shootproof/openapi/shootproof-service-description-api-openapi.yml
- filename: shootproof-studios-api-openapi.yml
  format: yaml
  label: ShootProof Studios API
  slug: shootproof-studios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shootproof/openapi/shootproof-studios-api-openapi.yml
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
  dnssec_validated: true
  domain: shootproof.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - stripe
hosts:
- cert_expires: Feb 21 11:52:20 2027 GMT
  host: www.shootproof.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 23:59:59 2027 GMT
  host: developer.shootproof.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: api.shootproof.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ShootProof Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShootProof, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ShootProof
provider_slug: shootproof
slug: shootproof-domain-security
source_filename: shootproof-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shootproof.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 11:52:20 2027 GMT\n  hsts: null\n- host: developer.shootproof.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:59:59 2027 GMT\n  hsts: false\n- host: api.shootproof.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: shootproof.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/shootproof/security/shootproof-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Photography
- Client Galleries
- Proofing
- Digital Downloads
- Photo Studio Management
- E-Commerce
- Software-as-a-Service
---
