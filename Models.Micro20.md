# Microlite 20 Models

## Input Models

Input models are those that can be taken as request body data by API routes. Fields are required unless explicitly stated as optional.

### NewCharacter
- `CampaignId` (*string*) [Optional]
  - If provided, must be a valid UUID
- `Name` (*string*)
- `Height` (*string*) [Optional]
- `Weight` (*string*) [Optional]
- `HairColor` (*string*) [Optional]
- `EyeColor` (*string*) [Optional]
- `Strength` (*int*)
  - Must be within 3 and 18 (within valid 3d6 range)
- `Dexterity` (*int*)
  - Must be within 3 and 18 (within valid 3d6 range)
- `Mind` (*int*)
  - Must be within 3 and 18 (within valid 3d6 range)
- `Race` (*int*)
  - Must be valid Micro20RaceType
- `Class` (*int*)
  - Must be valid Micro20ClassType

### CharacterModification
- `CampaignId` (*string*) [Optional]
  - If provided, must be a valid UUID
- `Name` (*string*) [Optional]
- `Height` (*string*) [Optional]
- `Weight` (*string*) [Optional]
- `HairColor` (*string*) [Optional]
- `EyeColor` (*string*) [Optional]
- `Strength` (*int*) [Optional]
  - If provided, must be within 3 and 18 (within valid 3d6 range)
- `Dexterity` (*int*) [Optional]
  - If provided, must be within 3 and 18 (within valid 3d6 range)
- `Mind` (*int*) [Optional]
  - If provided, must be within 3 and 18 (within valid 3d6 range)
- `Level` (*int*) [Optional]
  - If provided, must be within 1 and 100

## Return Models

Return models are those that can be returned by API routes. The fields listed will always be returned unless otherwise noted.

### CampaignView
- `campaignId` (*string*)
- `name` (*string*)
- `gmUserId` (*string*)
- `characters` (*[CharacterSheet](#CharacterSheet)*[] | *null*)

### CharacterSheet
- `Details` (*object*)
  - `CharacterId` (*string*)
  - `CampaignId` (*string* | *null*)
  - `UserId` (*string*)
  - `Name` (*string*)
  - `Height` (*string* | *null*)
  - `Weight` (*string* | *null*)
  - `HairColor` (*string* | *null*)
  - `EyeColor` (*string* | *null*)
  - `Race` (*enum Micro20RaceType*)
  - `Class` (*enum Micro20ClassType*)
  - `Level` (*int*)
- `BaseStats` (*object*)
  - `Strength` (*int*)
  - `Dexterity` (*int*)
  - `Mind` (*int*)
- `Modifiers` (*object*)
  - `Strength` (*int*)
  - `Dexterity` (*int*)
  - `Mind` (*int*)