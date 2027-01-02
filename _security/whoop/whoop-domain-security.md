---
api_specs:
- filename: whoop-activity-id-mapping-api-openapi.yml
  format: yaml
  label: WHOOP Activity ID Mapping API
  slug: whoop-activity-id-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoop/openapi/whoop-activity-id-mapping-api-openapi.yml
- filename: whoop-cycle-api-openapi.yml
  format: yaml
  label: WHOOP Cycle API
  slug: whoop-cycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoop/openapi/whoop-cycle-api-openapi.yml
- filename: whoop-partner-api-openapi.yml
  format: yaml
  label: WHOOP Partner API
  slug: whoop-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoop/openapi/whoop-partner-api-openapi.yml
- filename: whoop-recovery-api-openapi.yml
  format: yaml
  label: WHOOP Recovery API
  slug: whoop-recovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoop/openapi/whoop-recovery-api-openapi.yml
- filename: whoop-sleep-api-openapi.yml
  format: yaml
  label: WHOOP Sleep API
  slug: whoop-sleep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoop/openapi/whoop-sleep-api-openapi.yml
- filename: whoop-user-api-openapi.yml
  format: yaml
  label: WHOOP User API
  slug: whoop-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoop/openapi/whoop-user-api-openapi.yml
- filename: whoop-workout-api-openapi.yml
  format: yaml
  label: WHOOP Workout API
  slug: whoop-workout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoop/openapi/whoop-workout-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: whoop.com
  spf: true
hosts:
- cert_expires: Jan 30 15:55:32 2027 GMT
  host: www.whoop.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: developer.whoop.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 10 04:56:53 2027 GMT
  host: api.prod.whoop.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WHOOP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WHOOP, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: WHOOP
provider_slug: whoop
slug: whoop-domain-security
source_filename: whoop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.whoop.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 15:55:32 2027 GMT\n  hsts: null\n- host: developer.whoop.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: false\n- host: api.prod.whoop.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 04:56:53 2027 GMT\n  hsts: null\ndomains:\n- domain: whoop.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whoop/security/whoop-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Fitness
- Wearables
- Health
- Recovery
- Sleep
- Workouts
- Strain
- Heart Rate
- Performance
- Wellness
---
