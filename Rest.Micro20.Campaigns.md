# Microlite 20 Campaigns REST API

[CampaignModel]: /GMBuddy/gmbuddy-backend/wiki/Models.Micro20.Campaign "Microlite 20 Campaign"

## Table of contents
- [Create a campaign](#create-a-campaign)
- [Get a campaign](#get-a-single-campaign)
- [Get all campaigns](#get-all-campaigns-for-a-user)

## Create a campaign
### Action: `POST /micro20/campaigns`
### Body parameters:
- `Name` (*string*, required)

### Returns: [Campaign][CampaignModel]

<br/>

## Get a single campaign

### Action: `GET /micro20/campaigns/{id}`
### Route parameters:
- `Id` (*Guid*, required)

### Returns: [Campaign][CampaignModel]

<br/>

## Get all campaigns for a user
### Action: `GET /micro20/campaigns`

### Returns: [Campaign][CampaignModel][]