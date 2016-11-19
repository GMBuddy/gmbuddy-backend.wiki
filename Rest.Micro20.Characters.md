[CharacterSheet]: /GMBuddy/gmbuddy-backend/wiki/Models.Micro20#charactersheet "Microlite 20 Character Sheet"

# Microlite 20 Characters REST API

Fields are required unless explicitly stated as optional.

## Table of contents
- [Get all characters](#get-all-characters)
- [Get a single character](#get-a-single-character)
- [Create a character](#create-a-character)
- [Modify a character](#modify-a-character)

## Get all characters
### Action: `GET /micro20/characters`

### Returns: [Character Sheet][CharacterSheet][]

<br/>

## Get a single character

### Action: `GET /micro20/characters/{id}`
### Route parameters:
- `Id` (*string*)

### Returns: [Character Sheet][CharacterSheet]

<br/>

## Create a character
### Action: `POST /micro20/characters`

### Body parameters: [New Character](/GMBuddy/gmbuddy-backend/wiki/Models.Micro20#newcharacter)

### Returns:
- `CharacterId` (*string*)

<br/>

## Create a character
### Action: `POST /micro20/characters`

### Body parameters: [Character Modification](/GMBuddy/gmbuddy-backend/wiki/Models.Micro20#charactermodification)

### Returns: `204 No Content`