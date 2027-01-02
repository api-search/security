---
api_specs:
- filename: xmatters-devices-api-openapi.yml
  format: yaml
  label: xMatters Devices API
  slug: xmatters-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmatters/openapi/xmatters-devices-api-openapi.yml
- filename: xmatters-events-api-openapi.yml
  format: yaml
  label: xMatters Events API
  slug: xmatters-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmatters/openapi/xmatters-events-api-openapi.yml
- filename: xmatters-groups-api-openapi.yml
  format: yaml
  label: xMatters Groups API
  slug: xmatters-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmatters/openapi/xmatters-groups-api-openapi.yml
- filename: xmatters-integrations-api-openapi.yml
  format: yaml
  label: xMatters Integrations API
  slug: xmatters-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmatters/openapi/xmatters-integrations-api-openapi.yml
- filename: xmatters-people-api-openapi.yml
  format: yaml
  label: xMatters People API
  slug: xmatters-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmatters/openapi/xmatters-people-api-openapi.yml
- filename: xmatters-plans-api-openapi.yml
  format: yaml
  label: xMatters Plans API
  slug: xmatters-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmatters/openapi/xmatters-plans-api-openapi.yml
- filename: xmatters-scenarios-api-openapi.yml
  format: yaml
  label: xMatters Scenarios API
  slug: xmatters-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmatters/openapi/xmatters-scenarios-api-openapi.yml
- filename: xmatters-services-api-openapi.yml
  format: yaml
  label: xMatters Services API
  slug: xmatters-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmatters/openapi/xmatters-services-api-openapi.yml
- filename: xmatters-shifts-api-openapi.yml
  format: yaml
  label: xMatters Shifts API
  slug: xmatters-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmatters/openapi/xmatters-shifts-api-openapi.yml
- filename: xmatters-on-call-api-openapi.yml
  format: yaml
  label: xMatters On Call API
  slug: xmatters-on-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmatters/openapi/xmatters-on-call-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "digicert.com"
  - 0 issue "amazon.com"
  - 0 iodef "mailto:security@xmatters.com"
  - 0 issuewild "pki.goog"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: xmatters.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: www.xmatters.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 20:05:58 2027 GMT
  host: help.xmatters.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: xMatters Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xMatters, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: xMatters
provider_slug: xmatters
slug: xmatters-domain-security
source_filename: xmatters-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.xmatters.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: false\n- host: help.xmatters.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 20:05:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: xmatters.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 iodef \"mailto:security@xmatters.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xmatters/security/xmatters-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Incident Management
- On-Call
- Alerting
- Service Reliability
- DevOps
- Communications
- Workflow Automation
---
