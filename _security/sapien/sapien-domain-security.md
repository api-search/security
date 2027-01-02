---
api_specs:
- filename: sapien-datapoints-api-openapi.yml
  format: yaml
  label: Sapien Datapoints API
  slug: sapien-datapoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sapien/openapi/sapien-datapoints-api-openapi.yml
- filename: sapien-projects-api-openapi.yml
  format: yaml
  label: Sapien Projects API
  slug: sapien-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sapien/openapi/sapien-projects-api-openapi.yml
- filename: sapien-system-api-openapi.yml
  format: yaml
  label: Sapien System API
  slug: sapien-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sapien/openapi/sapien-system-api-openapi.yml
- filename: sapien-upload-sessions-api-openapi.yml
  format: yaml
  label: Sapien Upload Sessions API
  slug: sapien-upload-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sapien/openapi/sapien-upload-sessions-api-openapi.yml
- filename: sapien-validators-api-openapi.yml
  format: yaml
  label: Sapien Validators API
  slug: sapien-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sapien/openapi/sapien-validators-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: sapien.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: true
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "certainly.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: railway.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - google
  - postman
hosts:
- cert_expires: Dec 31 15:32:54 2026 GMT
  host: www.sapien.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 13:10:59 2027 GMT
  host: docs.sapien.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 03:01:42 2027 GMT
  host: sapien-poq.up.railway.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sapien Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sapien, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Sapien
provider_slug: sapien
slug: sapien-domain-security
source_filename: sapien-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sapien.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 15:32:54 2026 GMT\n  hsts: null\n- host: docs.sapien.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 13:10:59 2027 GMT\n  hsts: false\n- host: sapien-poq.up.railway.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:01:42 2027 GMT\n  hsts: null\ndomains:\n- domain: sapien.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: railway.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"certainly.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sapien/security/sapien-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Data Quality
- Data Labeling
- Machine Learning
- Human-in-the-loop
- Attestation
- Blockchain
- Consensus
- MCP
---
