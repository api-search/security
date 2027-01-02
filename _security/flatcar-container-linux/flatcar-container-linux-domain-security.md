---
api_specs:
- filename: flatcar-container-linux-activity-api-openapi.yml
  format: yaml
  label: Flatcar Container Linux Activity API
  slug: flatcar-container-linux-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatcar-container-linux/openapi/flatcar-container-linux-activity-api-openapi.yml
- filename: flatcar-container-linux-apps-api-openapi.yml
  format: yaml
  label: Flatcar Container Linux Apps API
  slug: flatcar-container-linux-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatcar-container-linux/openapi/flatcar-container-linux-apps-api-openapi.yml
- filename: flatcar-container-linux-channels-api-openapi.yml
  format: yaml
  label: Flatcar Container Linux Channels API
  slug: flatcar-container-linux-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatcar-container-linux/openapi/flatcar-container-linux-channels-api-openapi.yml
- filename: flatcar-container-linux-config-api-openapi.yml
  format: yaml
  label: Flatcar Container Linux Config API
  slug: flatcar-container-linux-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatcar-container-linux/openapi/flatcar-container-linux-config-api-openapi.yml
- filename: flatcar-container-linux-health-api-openapi.yml
  format: yaml
  label: Flatcar Container Linux Health API
  slug: flatcar-container-linux-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatcar-container-linux/openapi/flatcar-container-linux-health-api-openapi.yml
- filename: flatcar-container-linux-instances-api-openapi.yml
  format: yaml
  label: Flatcar Container Linux Instances API
  slug: flatcar-container-linux-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatcar-container-linux/openapi/flatcar-container-linux-instances-api-openapi.yml
- filename: flatcar-container-linux-login-api-openapi.yml
  format: yaml
  label: Flatcar Container Linux Login API
  slug: flatcar-container-linux-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatcar-container-linux/openapi/flatcar-container-linux-login-api-openapi.yml
- filename: flatcar-container-linux-update-api-openapi.yml
  format: yaml
  label: Flatcar Container Linux Update API
  slug: flatcar-container-linux-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatcar-container-linux/openapi/flatcar-container-linux-update-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flatcar.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flatcar-linux.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 12 08:18:32 2027 GMT
  host: www.flatcar.org
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: nebraska.flatcar-linux.org
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Flatcar Container Linux Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flatcar Container Linux, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Flatcar Container Linux
provider_slug: flatcar-container-linux
slug: flatcar-container-linux-domain-security
source_filename: flatcar-container-linux-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flatcar.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 08:18:32 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: nebraska.flatcar-linux.org\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: flatcar.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: flatcar-linux.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flatcar-container-linux/security/flatcar-container-linux-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cloud-Native
- Containers
- Immutable Infrastructure
- Incubating
- Linux
- Operating System
---
