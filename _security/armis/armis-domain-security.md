---
api_specs:
- filename: armis-alerts-api-openapi.yml
  format: yaml
  label: Armis Alerts API
  slug: armis-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armis/openapi/armis-alerts-api-openapi.yml
- filename: armis-arp-api-openapi.yml
  format: yaml
  label: Armis ARP API
  slug: armis-arp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armis/openapi/armis-arp-api-openapi.yml
- filename: armis-assets-api-openapi.yml
  format: yaml
  label: Armis Assets API
  slug: armis-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armis/openapi/armis-assets-api-openapi.yml
- filename: armis-authentication-api-openapi.yml
  format: yaml
  label: Armis Authentication API
  slug: armis-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armis/openapi/armis-authentication-api-openapi.yml
- filename: armis-boundaries-api-openapi.yml
  format: yaml
  label: Armis Boundaries API
  slug: armis-boundaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armis/openapi/armis-boundaries-api-openapi.yml
- filename: armis-collectors-api-openapi.yml
  format: yaml
  label: Armis Collectors API
  slug: armis-collectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armis/openapi/armis-collectors-api-openapi.yml
- filename: armis-data-export-api-openapi.yml
  format: yaml
  label: Armis Data Export API
  slug: armis-data-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armis/openapi/armis-data-export-api-openapi.yml
- filename: armis-device-custom-properties-api-openapi.yml
  format: yaml
  label: Armis Device Custom Properties API
  slug: armis-device-custom-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armis/openapi/armis-device-custom-properties-api-openapi.yml
- filename: armis-integrations-api-openapi.yml
  format: yaml
  label: Armis Integrations API
  slug: armis-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armis/openapi/armis-integrations-api-openapi.yml
- filename: armis-policies-api-openapi.yml
  format: yaml
  label: Armis Policies API
  slug: armis-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armis/openapi/armis-policies-api-openapi.yml
- filename: armis-sites-api-openapi.yml
  format: yaml
  label: Armis Sites API
  slug: armis-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armis/openapi/armis-sites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: armis.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - dropbox
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Mar  1 17:56:00 2027 GMT
  host: www.armis.com
  hsts: null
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
- cert_expires: Feb 27 19:10:02 2027 GMT
  host: dev.armis.com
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
- cert_expires: Jan 27 21:06:08 2027 GMT
  host: api.armis.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Armis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Armis, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Armis
provider_slug: armis
slug: armis-domain-security
source_filename: armis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.armis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 17:56:00 2027 GMT\n  hsts: null\n- host: dev.armis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 19:10:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.armis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:06:08 2027 GMT\n  hsts: false\ndomains:\n- domain: armis.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazontrust.com\"\
  \n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - slack\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/armis/security/armis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Defense Government
- Security
- Cybersecurity
- Asset Intelligence
- Exposure Management
- IoT
- OT Security
- Vulnerability Management
- Developer Tools
---
