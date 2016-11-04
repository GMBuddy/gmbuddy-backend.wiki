# Microlite 20 Campaign Model

## Fields
- `campaignId` (*string*)
- `name` (*string*)
- `gmUserId` (*string*)
- `characters` ([Character](/GMBuddy/gmbuddy-backend/wiki/Models.Micro20.Character)[])
  - Remarks: This currently returns the internal database "Character" model rather than the "Sheet" model returned by all of the character routes. Expect this property to change in the future.