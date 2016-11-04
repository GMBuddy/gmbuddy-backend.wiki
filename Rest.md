# Rest API

Our REST API is our primary internet-facing API, in addition to our upcoming WebSocket-based API. To use this API, all requests must use `localhost:5001` in development or `api.gmbuddy.com` in production as the host to all requests -- when a route says it lives at, for example, `/micro20/campaigns`, it really means `localhost:5001/micro20/campaigns` or `api.gmbuddy.com/micro20/campaigns`.

All requests follow the schema `VERB /{gametype}/{datatype}/{filter}` unless otherwise explicitly stated. For example, to get a single micro20 campaign, the request is `GET /micro20/campaigns/{id}`, while modifying a micro20 character is `PUT /micro20/characters/{id}`.

Additionally, all requests require authentication unless explicitly stated otherwise. Authentication must be through the `Authentication` header, whose value must be `Bearer <token>`, where `<token>` is an access token recieved from [the account system](/GMBuddy/gmbuddy-backend/wiki/Accounts#Getting_An_Access_Token)