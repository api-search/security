---
api_specs:
- filename: trellix-action-history-api-openapi.yml
  format: yaml
  label: Trellix Action History API
  slug: trellix-action-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellix/openapi/trellix-action-history-api-openapi.yml
- filename: trellix-affected-hosts-api-openapi.yml
  format: yaml
  label: Trellix Affected Hosts API
  slug: trellix-affected-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellix/openapi/trellix-affected-hosts-api-openapi.yml
- filename: trellix-alerts-api-openapi.yml
  format: yaml
  label: Trellix Alerts API
  slug: trellix-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellix/openapi/trellix-alerts-api-openapi.yml
- filename: trellix-detections-api-openapi.yml
  format: yaml
  label: Trellix Detections API
  slug: trellix-detections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellix/openapi/trellix-detections-api-openapi.yml
- filename: trellix-devices-api-openapi.yml
  format: yaml
  label: Trellix Devices API
  slug: trellix-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellix/openapi/trellix-devices-api-openapi.yml
- filename: trellix-epo-api-openapi.yml
  format: yaml
  label: Trellix Epo API
  slug: trellix-epo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellix/openapi/trellix-epo-api-openapi.yml
- filename: trellix-events-api-openapi.yml
  format: yaml
  label: Trellix Events API
  slug: trellix-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellix/openapi/trellix-events-api-openapi.yml
- filename: trellix-groups-api-openapi.yml
  format: yaml
  label: Trellix Groups API
  slug: trellix-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellix/openapi/trellix-groups-api-openapi.yml
- filename: trellix-queries-api-openapi.yml
  format: yaml
  label: Trellix Queries API
  slug: trellix-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellix/openapi/trellix-queries-api-openapi.yml
- filename: trellix-reactions-api-openapi.yml
  format: yaml
  label: Trellix Reactions API
  slug: trellix-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellix/openapi/trellix-reactions-api-openapi.yml
- filename: trellix-response-actions-api-openapi.yml
  format: yaml
  label: Trellix Response Actions API
  slug: trellix-response-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellix/openapi/trellix-response-actions-api-openapi.yml
- filename: trellix-searches-api-openapi.yml
  format: yaml
  label: Trellix Searches API
  slug: trellix-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellix/openapi/trellix-searches-api-openapi.yml
- filename: trellix-threats-api-openapi.yml
  format: yaml
  label: Trellix Threats API
  slug: trellix-threats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellix/openapi/trellix-threats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issuewild "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trellix.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: www.trellix.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 17:04:28 2027 GMT
  host: docs.trellix.com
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
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: api.manage.trellix.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trellix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trellix, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Trellix
provider_slug: trellix
slug: trellix-domain-security
source_filename: trellix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trellix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: null\n- host: docs.trellix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 17:04:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.manage.trellix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: trellix.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: none\n\
  \  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trellix/security/trellix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Security
- Cybersecurity
- Endpoint Security
- Threat Detection
- Threat Intelligence
- XDR
---
