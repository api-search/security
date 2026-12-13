---
api_specs:
- filename: ipgeolocation-asn-lookup-api-openapi.yml
  format: yaml
  label: IPGeolocation.io ASN Lookup API
  slug: ipgeolocation-asn-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipgeolocation/openapi/ipgeolocation-asn-lookup-api-openapi.yml
- filename: ipgeolocation-astronomy-api-openapi.yml
  format: yaml
  label: IPGeolocation.io Astronomy API
  slug: ipgeolocation-astronomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipgeolocation/openapi/ipgeolocation-astronomy-api-openapi.yml
- filename: ipgeolocation-ip-abuse-contact-api-openapi.yml
  format: yaml
  label: IPGeolocation.io IP Abuse Contact API
  slug: ipgeolocation-ip-abuse-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipgeolocation/openapi/ipgeolocation-ip-abuse-contact-api-openapi.yml
- filename: ipgeolocation-ip-geolocation-api-openapi.yml
  format: yaml
  label: IPGeolocation.io IP Geolocation API
  slug: ipgeolocation-ip-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipgeolocation/openapi/ipgeolocation-ip-geolocation-api-openapi.yml
- filename: ipgeolocation-ip-security-api-openapi.yml
  format: yaml
  label: IPGeolocation.io IP Security API
  slug: ipgeolocation-ip-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipgeolocation/openapi/ipgeolocation-ip-security-api-openapi.yml
- filename: ipgeolocation-timezone-api-openapi.yml
  format: yaml
  label: IPGeolocation.io Timezone API
  slug: ipgeolocation-timezone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipgeolocation/openapi/ipgeolocation-timezone-api-openapi.yml
- filename: ipgeolocation-user-agent-api-openapi.yml
  format: yaml
  label: IPGeolocation.io User Agent API
  slug: ipgeolocation-user-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipgeolocation/openapi/ipgeolocation-user-agent-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: ipgeolocation.io
  spf: true
hosts:
- cert_expires: Feb 13 11:59:34 2027 GMT
  host: ipgeolocation.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 13 04:51:17 2027 GMT
  host: api.ipgeolocation.io
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 27 07:19:02 2027 GMT
  host: mcp.ipgeolocation.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: IPGeolocation.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IPGeolocation.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: IPGeolocation.io
provider_slug: ipgeolocation
slug: ipgeolocation-domain-security
source_filename: ipgeolocation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ipgeolocation.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 11:59:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ipgeolocation.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 04:51:17 2027 GMT\n  hsts: false\n- host: mcp.ipgeolocation.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:19:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ipgeolocation.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ipgeolocation/security/ipgeolocation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IP Geolocation
- IP Intelligence
- IP Security
- ASN Lookup
- Abuse Contact
- Timezone
- Astronomy
- User Agent
- Threat Intelligence
- Public APIs
---
