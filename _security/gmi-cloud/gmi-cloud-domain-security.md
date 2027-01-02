---
api_specs:
- filename: gmi-cloud-baremetals-api-openapi.yml
  format: yaml
  label: GMI Cloud Baremetals API
  slug: gmi-cloud-baremetals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-baremetals-api-openapi.yml
- filename: gmi-cloud-containers-api-openapi.yml
  format: yaml
  label: GMI Cloud Containers API
  slug: gmi-cloud-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-containers-api-openapi.yml
- filename: gmi-cloud-elastic-ips-api-openapi.yml
  format: yaml
  label: GMI Cloud Elastic Ips API
  slug: gmi-cloud-elastic-ips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-elastic-ips-api-openapi.yml
- filename: gmi-cloud-firewalls-api-openapi.yml
  format: yaml
  label: GMI Cloud Firewalls API
  slug: gmi-cloud-firewalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-firewalls-api-openapi.yml
- filename: gmi-cloud-idcs-api-openapi.yml
  format: yaml
  label: GMI Cloud Idcs API
  slug: gmi-cloud-idcs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-idcs-api-openapi.yml
- filename: gmi-cloud-images-api-openapi.yml
  format: yaml
  label: GMI Cloud Images API
  slug: gmi-cloud-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-images-api-openapi.yml
- filename: gmi-cloud-invitations-api-openapi.yml
  format: yaml
  label: GMI Cloud Invitations API
  slug: gmi-cloud-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-invitations-api-openapi.yml
- filename: gmi-cloud-logs-api-openapi.yml
  format: yaml
  label: GMI Cloud Logs API
  slug: gmi-cloud-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-logs-api-openapi.yml
- filename: gmi-cloud-me-api-openapi.yml
  format: yaml
  label: GMI Cloud Me API
  slug: gmi-cloud-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-me-api-openapi.yml
- filename: gmi-cloud-oauth-api-openapi.yml
  format: yaml
  label: GMI Cloud OAuth API
  slug: gmi-cloud-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-oauth-api-openapi.yml
- filename: gmi-cloud-organizations-api-openapi.yml
  format: yaml
  label: GMI Cloud Organizations API
  slug: gmi-cloud-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-organizations-api-openapi.yml
- filename: gmi-cloud-sandbox-api-openapi.yml
  format: yaml
  label: GMI Cloud Sandbox API
  slug: gmi-cloud-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-sandbox-api-openapi.yml
- filename: gmi-cloud-sandbox-exec-api-openapi.yml
  format: yaml
  label: GMI Cloud Sandbox Exec API
  slug: gmi-cloud-sandbox-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-sandbox-exec-api-openapi.yml
- filename: gmi-cloud-sandbox-files-api-openapi.yml
  format: yaml
  label: GMI Cloud Sandbox Files API
  slug: gmi-cloud-sandbox-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-sandbox-files-api-openapi.yml
- filename: gmi-cloud-sandboxtemplate-api-openapi.yml
  format: yaml
  label: GMI Cloud Sandbox Template API
  slug: gmi-cloud-sandboxtemplate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-sandboxtemplate-api-openapi.yml
- filename: gmi-cloud-templates-api-openapi.yml
  format: yaml
  label: GMI Cloud Templates API
  slug: gmi-cloud-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-templates-api-openapi.yml
- filename: gmi-cloud-users-api-openapi.yml
  format: yaml
  label: GMI Cloud Users API
  slug: gmi-cloud-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-users-api-openapi.yml
- filename: gmi-cloud-vpcs-api-openapi.yml
  format: yaml
  label: GMI Cloud Vpcs API
  slug: gmi-cloud-vpcs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmi-cloud/openapi/gmi-cloud-vpcs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: gmicloud.ai
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gmi-serving.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 03:18:10 2027 GMT
  host: www.gmicloud.ai
  hsts: false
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
- cert_expires: Feb  7 21:32:21 2027 GMT
  host: docs.gmicloud.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 01:00:32 2027 GMT
  host: api.gmi-serving.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GMI Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GMI Cloud, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: GMI Cloud
provider_slug: gmi-cloud
slug: gmi-cloud-domain-security
source_filename: gmi-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gmicloud.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 03:18:10 2027 GMT\n  hsts: false\n- host: docs.gmicloud.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 21:32:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.gmi-serving.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 01:00:32 2027 GMT\n  hsts: null\ndomains:\n- domain: gmicloud.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gmi-serving.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gmi-cloud/security/gmi-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Inference
- GPU Cloud
- LLM
- Model Routing
- Sandbox
- Infrastructure
---
