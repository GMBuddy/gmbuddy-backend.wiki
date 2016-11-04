# Microlite 20 Campaigns REST API

## Table of contents
- [Create a campaign](#create-a-campaign)
- [Get a campaign](#get-a-single-campaign)

## Create a campaign
### Action: `POST /micro20/campaigns`
### Route parameters:
None
### Body parameters:
- `Name` (*string*, required)

<br/>

## Get a single campaign

### Action: `GET /micro20/campaigns/{id}`
### Route parameters:
- `Id` (*Guid*, required)

<br/>

## Get all campaigns for a user
### Action: `GET /micro20/campaigns`
### Route parameters:
None
