---
api_specs:
- filename: goodyear-tire-and-rubber-catalog-api-openapi.yml
  format: yaml
  label: Goodyear Tire & Rubber Catalog API
  slug: goodyear-tire-and-rubber-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodyear-tire-and-rubber/openapi/goodyear-tire-and-rubber-catalog-api-openapi.yml
- filename: goodyear-tire-and-rubber-friction-api-openapi.yml
  format: yaml
  label: Goodyear Tire & Rubber Friction API
  slug: goodyear-tire-and-rubber-friction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodyear-tire-and-rubber/openapi/goodyear-tire-and-rubber-friction-api-openapi.yml
- filename: goodyear-tire-and-rubber-service-tickets-api-openapi.yml
  format: yaml
  label: Goodyear Tire & Rubber Service Tickets API
  slug: goodyear-tire-and-rubber-service-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodyear-tire-and-rubber/openapi/goodyear-tire-and-rubber-service-tickets-api-openapi.yml
- filename: goodyear-tire-and-rubber-tires-api-openapi.yml
  format: yaml
  label: Goodyear Tire & Rubber Tires API
  slug: goodyear-tire-and-rubber-tires-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodyear-tire-and-rubber/openapi/goodyear-tire-and-rubber-tires-api-openapi.yml
- filename: goodyear-tire-and-rubber-work-orders-api-openapi.yml
  format: yaml
  label: Goodyear Tire & Rubber Work Orders API
  slug: goodyear-tire-and-rubber-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodyear-tire-and-rubber/openapi/goodyear-tire-and-rubber-work-orders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: goodyear.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - docusign
  - facebook
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: goodyearsightline.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 04:47:59 2027 GMT
  host: www.goodyear.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 23 16:11:42 2027 GMT
  host: developer.goodyearsightline.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: gaas-portal.goodyear.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Goodyear Tire & Rubber Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Goodyear Tire & Rubber, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Goodyear Tire & Rubber
provider_slug: goodyear-tire-and-rubber
slug: goodyear-tire-and-rubber-domain-security
source_filename: goodyear-tire-and-rubber-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.goodyear.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 04:47:59 2027 GMT\n  hsts: null\n- host: developer.goodyearsightline.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 16:11:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gaas-portal.goodyear.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: goodyear.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: goodyearsightline.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/goodyear-tire-and-rubber/security/goodyear-tire-and-rubber-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Connected Vehicles
- Fleet Management
- IoT
- Telematics
- Tires
---
