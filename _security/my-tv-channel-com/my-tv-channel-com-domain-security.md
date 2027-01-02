---
api_specs:
- filename: my-tv-channel-com-account-api-openapi.yml
  format: yaml
  label: My TV Channel Account API
  slug: my-tv-channel-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/my-tv-channel-com/openapi/my-tv-channel-com-account-api-openapi.yml
- filename: my-tv-channel-com-channels-api-openapi.yml
  format: yaml
  label: My TV Channel Channels API
  slug: my-tv-channel-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/my-tv-channel-com/openapi/my-tv-channel-com-channels-api-openapi.yml
- filename: my-tv-channel-com-content-api-openapi.yml
  format: yaml
  label: My TV Channel Content API
  slug: my-tv-channel-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/my-tv-channel-com/openapi/my-tv-channel-com-content-api-openapi.yml
- filename: my-tv-channel-com-scheduling-api-openapi.yml
  format: yaml
  label: My TV Channel Scheduling API
  slug: my-tv-channel-com-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/my-tv-channel-com/openapi/my-tv-channel-com-scheduling-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: my-tv-channel.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 02:55:46 2027 GMT
  host: my-tv-channel.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: My TV Channel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for My TV Channel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: My TV Channel
provider_slug: my-tv-channel-com
slug: my-tv-channel-com-domain-security
source_filename: my-tv-channel-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: my-tv-channel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 02:55:46 2027 GMT\n  hsts: false\ndomains:\n- domain: my-tv-channel.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/my-tv-channel-com/security/my-tv-channel-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Media
- Streaming
- Video
- Platform
- Creators
---
