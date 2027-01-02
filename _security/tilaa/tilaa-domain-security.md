---
api_specs:
- filename: tilaa-openapi-generated.yml
  format: yaml
  label: Tilaa REST API
  slug: tilaa-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilaa/openapi/_ae-authored/tilaa-openapi-generated.yml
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
  domain: tilaa.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - microsoft
hosts:
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: tilaa.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 14 23:39:54 2027 GMT
  host: support.tilaa.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: api.tilaa.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tilaa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tilaa, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tilaa
provider_slug: tilaa
slug: tilaa-domain-security
source_filename: tilaa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tilaa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: false\n- host: support.tilaa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:39:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tilaa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tilaa.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tilaa/security/tilaa-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Cloud Hosting
- VPS
- Infrastructure
- Serverless Containers
- Database
- GraphQL
- Netherlands
---
