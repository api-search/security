---
api_specs:
- filename: polymath-canbus-api-openapi.yml
  format: yaml
  label: Polymath Robotics CANBus API
  slug: polymath-canbus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymath/openapi/polymath-canbus-api-openapi.yml
- filename: polymath-filesystem-api-openapi.yml
  format: yaml
  label: Polymath Robotics Filesystem API
  slug: polymath-filesystem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymath/openapi/polymath-filesystem-api-openapi.yml
- filename: polymath-health-check-api-openapi.yml
  format: yaml
  label: Polymath Robotics Health Check API
  slug: polymath-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymath/openapi/polymath-health-check-api-openapi.yml
- filename: polymath-livekit-api-openapi.yml
  format: yaml
  label: Polymath Robotics Livekit API
  slug: polymath-livekit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymath/openapi/polymath-livekit-api-openapi.yml
- filename: polymath-media-api-openapi.yml
  format: yaml
  label: Polymath Robotics Media API
  slug: polymath-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymath/openapi/polymath-media-api-openapi.yml
- filename: polymath-ros-api-openapi.yml
  format: yaml
  label: Polymath Robotics Ros API
  slug: polymath-ros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymath/openapi/polymath-ros-api-openapi.yml
- filename: polymath-systemd-api-openapi.yml
  format: yaml
  label: Polymath Robotics Systemd API
  slug: polymath-systemd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymath/openapi/polymath-systemd-api-openapi.yml
- filename: polymath-teleop-control-api-openapi.yml
  format: yaml
  label: Polymath Robotics Teleop Control API
  slug: polymath-teleop-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymath/openapi/polymath-teleop-control-api-openapi.yml
- filename: polymath-vehicle-autonomy-api-openapi.yml
  format: yaml
  label: Polymath Robotics Vehicle Autonomy API
  slug: polymath-vehicle-autonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymath/openapi/polymath-vehicle-autonomy-api-openapi.yml
- filename: polymath-vehicle-operations-api-openapi.yml
  format: yaml
  label: Polymath Robotics Vehicle Operations API
  slug: polymath-vehicle-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymath/openapi/polymath-vehicle-operations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: polymathrobotics.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: polymathrobotics.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  5 01:19:34 2027 GMT
  host: www.polymathrobotics.com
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
- cert_expires: Jan 24 21:39:09 2027 GMT
  host: synapse.docs.polymathrobotics.dev
  hsts: false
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
- cert_expires: Feb 12 00:23:18 2027 GMT
  host: polyglot.polymathrobotics.dev
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Polymath Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Polymath Robotics, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Polymath Robotics
provider_slug: polymath
slug: polymath-domain-security
source_filename: polymath-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.polymathrobotics.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 01:19:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: synapse.docs.polymathrobotics.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 21:39:09 2027 GMT\n  hsts: false\n- host: polyglot.polymathrobotics.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 00:23:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: polymathrobotics.com\n  dnssec: false\n  dnssec_validated: false\n\
  \  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: polymathrobotics.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polymath/security/polymath-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Robotics
- Autonomy
- Industrial Vehicles
- Off-Highway
- Machine Learning
- Simulation
- Teleoperation
- Automation
- Artificial Intelligence
- Unmanned Vehicles
---
