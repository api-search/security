---
api_specs:
- filename: prophecyio-connections-api-openapi.yml
  format: yaml
  label: Prophecy.io Connections API
  slug: prophecyio-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prophecyio/openapi/prophecyio-connections-api-openapi.yml
- filename: prophecyio-fabrics-api-openapi.yml
  format: yaml
  label: Prophecy.io Fabrics API
  slug: prophecyio-fabrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prophecyio/openapi/prophecyio-fabrics-api-openapi.yml
- filename: prophecyio-pipeline-runs-api-openapi.yml
  format: yaml
  label: Prophecy.io Pipeline Runs API
  slug: prophecyio-pipeline-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prophecyio/openapi/prophecyio-pipeline-runs-api-openapi.yml
- filename: prophecyio-project-deployment-api-openapi.yml
  format: yaml
  label: Prophecy.io Project Deployment API
  slug: prophecyio-project-deployment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prophecyio/openapi/prophecyio-project-deployment-api-openapi.yml
- filename: prophecyio-secrets-api-openapi.yml
  format: yaml
  label: Prophecy.io Secrets API
  slug: prophecyio-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prophecyio/openapi/prophecyio-secrets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 iodef "mailto:security@prophecy.io"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prophecy.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prophecy.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 25 19:40:23 2027 GMT
  host: www.prophecy.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  8 21:19:13 2027 GMT
  host: docs.prophecy.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: app.prophecy.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Prophecy.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prophecy.io, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Prophecy.io
provider_slug: prophecyio
slug: prophecyio-domain-security
source_filename: prophecyio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.prophecy.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:40:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.prophecy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 21:19:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.prophecy.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: prophecy.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\
  \n  - 0 iodef \"mailto:security@prophecy.io\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: prophecy.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prophecyio/security/prophecyio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Engineering
- Data Pipeline
- ETL
- Apache Spark
- Databricks
- Snowflake
- Low-Code
- Analytics
- Artificial Intelligence
- Data Transformation
---
