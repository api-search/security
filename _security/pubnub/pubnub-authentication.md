---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pubnub-asyncapi.yml
  format: yaml
  label: PubNub REST API
  slug: rest-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/pubnub/asyncapi/pubnub-asyncapi.yml
- filename: pubnub-admin-openapi-generated.yml
  format: yaml
  label: PubNub Admin API
  slug: admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubnub/openapi/_ae-authored/pubnub-admin-openapi-generated.yml
- filename: pubnub-analytics-openapi-generated.yml
  format: yaml
  label: PubNub analytics API
  slug: analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubnub/openapi/_ae-authored/pubnub-analytics-openapi-generated.yml
- filename: pubnub-core-openapi-generated.yml
  format: yaml
  label: PubNub core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubnub/openapi/_ae-authored/pubnub-core-openapi-generated.yml
auth_types: []
description: Authentication schemes for PubNub
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PubNub Authentication
name_suffix: Authentication
oauth_flows: []
overview: PubNub declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PubNub
provider_slug: pubnub
scheme_count: 1
schemes:
- evidence: The **publish key** and **subscribe key** are bearer credentials for your app. Your app passes them to the SDK at initialization, and PubNub uses them to identify which keyset a connection belongs to.
  how_to_obtain: Copy the publish key (starts with `pub-c-`) and subscribe key (starts with `sub-c-`) from the Admin Portal.
  name: publish/subscribe key
  type: apiKey
slug: pubnub-authentication
source_filename: pubnub-authentication.yml
source_heading: Authentication Profile
source_url: https://www.pubnub.com/docs/architecture/authentication/set-up-your-account.md
source_yaml: "generated: '2026-12-08'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.pubnub.com/docs/architecture/authentication/set-up-your-account.md\nsources:\n- https://www.pubnub.com/docs/architecture/authentication/set-up-your-account.md\n- https://www.pubnub.com/docs/architecture/authentication/set-up-your-account\n- https://www.pubnub.com/docs/getting-started/quickstart.md\n- https://www.pubnub.com/docs/sdks/java\ndescription: Authentication schemes for PubNub\nschemes:\n- type: apiKey\n  name: publish/subscribe key\n  evidence: The **publish key** and **subscribe key** are bearer credentials for your app. Your app passes them to the SDK at initialization,\n    and PubNub uses them to identify which keyset a connection belongs to.\n  how_to_obtain: Copy the publish key (starts with `pub-c-`) and subscribe key (starts with `sub-c-`) from the Admin Portal.\ndocs: https://www.pubnub.com/docs/architecture/authentication/set-up-your-account.md\n"
source_yaml_url: https://artifacts.apis.io/pubnub/authentication/pubnub-authentication.yml
summary_line: 1 scheme
tags:
- Real-Time
- WebSocket
- Pub/Sub
- IoT
- Messaging
- Chat
- Presence
- Functions
---
