# Card Templates

Bludgeon cards have five types: Combatant, Terrain, Equipment, Spell, and Building. Each type has its own fields and rules.

## Combatant

The combatant JSON schema at `Import/Combatant.schema.json` is the authoritative definition of required fields and data types.

| Field | JSON property | Description |
|---|---|---|
| Name | `name` | Card name. |
| Cost | `cost` | Integer card cost. |
| Image | `image` | Artwork filename, conventionally lowercase snake_case. |
| Health | `health` | Integer health value (minimum 0). |
| Power | `power` | Integer power value (minimum 0). |
| Range | `range` | Integer range value (minimum 0). |
| Movement Speed | `movement_speed` | Integer movement value (minimum 0). |
| Upkeep | `upkeep` | Integer upkeep value. |
| Research | `research` | Integer research value. |
| Rarity | `rarity` | Card rarity. |
| Background | `background` | Object containing `country` and `profession` strings. |
| Proficiencies | `proficiencies` | List of proficiency strings. |
| Keywords | `keywords` | List of keyword objects, each with a `name` and `value`. |
| Additional Info | `additionalInfo` | Additional card information. |
| Flavor Text | `flavorText` | Flavor text displayed on the card. |

## Terrain

Template fields: To be defined.

## Equipment

Template fields: To be defined.

## Spell

Template fields: To be defined.

## Building

Template fields: To be defined.
