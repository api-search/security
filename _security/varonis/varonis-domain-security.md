---
api_specs:
- filename: varonis-alerts-api-openapi.yml
  format: yaml
  label: Varonis Alerts API
  slug: varonis-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varonis/openapi/varonis-alerts-api-openapi.yml
- filename: varonis-events-api-openapi.yml
  format: yaml
  label: Varonis Events API
  slug: varonis-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varonis/openapi/varonis-events-api-openapi.yml
- filename: varonis-threat-models-api-openapi.yml
  format: yaml
  label: Varonis Threat Models API
  slug: varonis-threat-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varonis/openapi/varonis-threat-models-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "digicert.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "godaddy.com"
  - 0 iodef "mailto:soc@varonis.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: varonis.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - cisco
  - docusign
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 17:24:16 2027 GMT
  host: www.varonis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.varonis.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Varonis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Varonis, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Varonis
provider_slug: varonis
slug: varonis-domain-security
source_filename: varonis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.varonis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 17:24:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.varonis.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: varonis.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 iodef \"mailto:soc@varonis.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/varonis/security/varonis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Security
- Compliance
- Data Analytics
- Data Governance
- Data Security
- Threat Detection
---
