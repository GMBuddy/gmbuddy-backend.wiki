# Microlite 20 Campaigns REST API

[CampaignView]: /GMBuddy/gmbuddy-backend/wiki/Models.Micro20#CampaignView "Microlite 20 Campaign"

## Table of contents
- [Create a campaign](#create-a-campaign)
- [Get a campaign](#get-a-single-campaign)
- [Get all campaigns](#get-all-campaigns-for-a-user)

## Create a campaign
### Action: `POST /micro20/campaigns`
### Body parameters:
- `Name` (*string*, required)

### Returns: [CampaignView][CampaignView]

<br/>

## Get a single campaign

### Action: `GET /micro20/campaigns/{id}`
### Route parameters:
- `Id` (*Guid*, required)

### Returns: [CampaignView][CampaignView]

<br/>

## Get all campaigns for a user
### Action: `GET /micro20/campaigns`

### Returns: [CampaignView][CampaignView][]