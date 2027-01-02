---
api_specs:
- filename: signsimple-app-agentdocuments-api-openapi.yml
  format: yaml
  label: Sign Simple Agent Documents API
  slug: signsimple-app-agentdocuments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsimple-app/openapi/signsimple-app-agentdocuments-api-openapi.yml
- filename: signsimple-app-agentsend-api-openapi.yml
  format: yaml
  label: Sign Simple Agent Send API
  slug: signsimple-app-agentsend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsimple-app/openapi/signsimple-app-agentsend-api-openapi.yml
- filename: signsimple-app-agentstatus-api-openapi.yml
  format: yaml
  label: Sign Simple Agent Status API
  slug: signsimple-app-agentstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsimple-app/openapi/signsimple-app-agentstatus-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: signsimple.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cloudfunctions.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 23:49:01 2027 GMT
  host: signsimple.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:34:45 2027 GMT
  host: us-central1-signsimple-app.cloudfunctions.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sign Simple Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sign Simple, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Sign Simple
provider_slug: signsimple-app
slug: signsimple-app-domain-security
source_filename: signsimple-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signsimple.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:49:01 2027 GMT\n  hsts: false\n- host: us-central1-signsimple-app.cloudfunctions.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:45 2027 GMT\n  hsts: null\ndomains:\n- domain: signsimple.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cloudfunctions.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signsimple-app/security/signsimple-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Signature
- Free
- Software-as-a-Service
- Document Management
---
