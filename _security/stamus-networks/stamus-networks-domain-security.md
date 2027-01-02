---
api_specs:
- filename: stamus-networks-compose-api-openapi.yml
  format: yaml
  label: Stamus Networks Compose API
  slug: stamus-networks-compose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamus-networks/openapi/stamus-networks-compose-api-openapi.yml
- filename: stamus-networks-config-api-openapi.yml
  format: yaml
  label: Stamus Networks Config API
  slug: stamus-networks-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamus-networks/openapi/stamus-networks-config-api-openapi.yml
- filename: stamus-networks-example-api-openapi.yml
  format: yaml
  label: Stamus Networks Example API
  slug: stamus-networks-example-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamus-networks/openapi/stamus-networks-example-api-openapi.yml
- filename: stamus-networks-logs-api-openapi.yml
  format: yaml
  label: Stamus Networks Logs API
  slug: stamus-networks-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamus-networks/openapi/stamus-networks-logs-api-openapi.yml
- filename: stamus-networks-reboot-api-openapi.yml
  format: yaml
  label: Stamus Networks Reboot API
  slug: stamus-networks-reboot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamus-networks/openapi/stamus-networks-reboot-api-openapi.yml
- filename: stamus-networks-upload-api-openapi.yml
  format: yaml
  label: Stamus Networks Upload API
  slug: stamus-networks-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamus-networks/openapi/stamus-networks-upload-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stamus-networks.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 07:48:47 2027 GMT
  host: www.stamus-networks.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stamus Networks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stamus Networks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stamus Networks
provider_slug: stamus-networks
slug: stamus-networks-domain-security
source_filename: stamus-networks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stamus-networks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:48:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stamus-networks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stamus-networks/security/stamus-networks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cybersecurity
- Network Detection and Response
- Threat Detection
- Suricata
- Network Security
---
