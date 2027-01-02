---
api_specs:
- filename: trainy-auth-api-openapi.yml
  format: yaml
  label: Trainy Auth API
  slug: trainy-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-auth-api-openapi.yml
- filename: trainy-dashboards-api-openapi.yml
  format: yaml
  label: Trainy Dashboards API
  slug: trainy-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-dashboards-api-openapi.yml
- filename: trainy-projects-api-openapi.yml
  format: yaml
  label: Trainy Projects API
  slug: trainy-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-projects-api-openapi.yml
- filename: trainy-runs-api-openapi.yml
  format: yaml
  label: Trainy Runs API
  slug: trainy-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-runs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@trainy.ai"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: trainy.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 11 11:31:56 2027 GMT
  host: trainy.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trainy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trainy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Trainy
provider_slug: trainy
slug: trainy-domain-security
source_filename: trainy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trainy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:31:56 2027 GMT\n  hsts: false\ndomains:\n- domain: trainy.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@trainy.ai\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trainy/security/trainy-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Machine Learning
- MLOps
- Experiment Tracking
- GPU
- Kubernetes
- AI Infrastructure
- MCP
---
