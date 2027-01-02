---
api_specs:
- filename: cisco-hardware-devices-api-openapi.yml
  format: yaml
  label: Cisco Hardware Devices API
  slug: cisco-hardware-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-devices-api-openapi.yml
- filename: cisco-hardware-administered-api-openapi.yml
  format: yaml
  label: Cisco Hardware Administered API
  slug: cisco-hardware-administered-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-administered-api-openapi.yml
- filename: cisco-hardware-appliance-api-openapi.yml
  format: yaml
  label: Cisco Hardware Appliance API
  slug: cisco-hardware-appliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-appliance-api-openapi.yml
- filename: cisco-hardware-camera-api-openapi.yml
  format: yaml
  label: Cisco Hardware Camera API
  slug: cisco-hardware-camera-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-camera-api-openapi.yml
- filename: cisco-hardware-campusgateway-api-openapi.yml
  format: yaml
  label: Cisco Hardware Campus Gateway API
  slug: cisco-hardware-campusgateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-campusgateway-api-openapi.yml
- filename: cisco-hardware-cellulargateway-api-openapi.yml
  format: yaml
  label: Cisco Hardware Cellular Gateway API
  slug: cisco-hardware-cellulargateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-cellulargateway-api-openapi.yml
- filename: cisco-hardware-insight-api-openapi.yml
  format: yaml
  label: Cisco Hardware Insight API
  slug: cisco-hardware-insight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-insight-api-openapi.yml
- filename: cisco-hardware-licensing-api-openapi.yml
  format: yaml
  label: Cisco Hardware Licensing API
  slug: cisco-hardware-licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-licensing-api-openapi.yml
- filename: cisco-hardware-networks-api-openapi.yml
  format: yaml
  label: Cisco Hardware Networks API
  slug: cisco-hardware-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-networks-api-openapi.yml
- filename: cisco-hardware-organizations-api-openapi.yml
  format: yaml
  label: Cisco Hardware Organizations API
  slug: cisco-hardware-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-organizations-api-openapi.yml
- filename: cisco-hardware-sensor-api-openapi.yml
  format: yaml
  label: Cisco Hardware Sensor API
  slug: cisco-hardware-sensor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-sensor-api-openapi.yml
- filename: cisco-hardware-sm-api-openapi.yml
  format: yaml
  label: Cisco Hardware Sm API
  slug: cisco-hardware-sm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-sm-api-openapi.yml
- filename: cisco-hardware-spaces-api-openapi.yml
  format: yaml
  label: Cisco Hardware Spaces API
  slug: cisco-hardware-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-spaces-api-openapi.yml
- filename: cisco-hardware-switch-api-openapi.yml
  format: yaml
  label: Cisco Hardware Switch API
  slug: cisco-hardware-switch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-switch-api-openapi.yml
- filename: cisco-hardware-wireless-api-openapi.yml
  format: yaml
  label: Cisco Hardware Wireless API
  slug: cisco-hardware-wireless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-wireless-api-openapi.yml
- filename: cisco-hardware-wirelesscontroller-api-openapi.yml
  format: yaml
  label: Cisco Hardware Wireless Controller API
  slug: cisco-hardware-wirelesscontroller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-wirelesscontroller-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 128 issuewild "ssl.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 128 issuewild "digicert.com"
  - 128 issuewild "identrust.com"
  - 128 iodef "mailto:infosec@cisco.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cisco.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - notion
  - postman
  - stripe
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: meraki.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
  - microsoft
  - miro
  - postman
hosts:
- cert_expires: May 20 20:22:31 2027 GMT
  host: www.cisco.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 03:13:44 2027 GMT
  host: developer.cisco.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 22:43:46 2027 GMT
  host: api.meraki.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cisco Hardware Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cisco Hardware, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cisco Hardware
provider_slug: cisco-hardware
slug: cisco-hardware-domain-security
source_filename: cisco-hardware-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cisco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 20:22:31 2027 GMT\n  hsts: null\n- host: developer.cisco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 03:13:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.meraki.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 22:43:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cisco.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issuewild \"ssl.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 128 issuewild \"digicert.com\"\n  - 128 issuewild \"identrust.com\"\n  - 128 iodef \"mailto:infosec@cisco.com\"\
  \n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  - postman\n  - stripe\n  - twilio\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: meraki.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - google\n  - microsoft\n  - miro\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cisco-hardware/security/cisco-hardware-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Hardware
- Infrastructure
- Networking
- Router
- Switches
---
