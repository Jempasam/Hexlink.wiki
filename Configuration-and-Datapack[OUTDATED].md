[OUTDATED]
# Configuration and Datapack
Hexlink use data resources for its configuration
## Data Structure
```
data
 ├─ [namespace] 
 │   ├─ hexlink_spirits
 │   │   └─[spirit_type_id].json
 │   │
 │   ├─ hexlink_extractors
 │   │   └─[spirit_extractor_id].json         

```


## Spirit Type
```
root
 ├─ use_soul : Boolean
 ├─ media_cost: Int
```
#### use_soul:
Do, manifesting a spirit of this types, need and cost a Soul

#### media_cost:
Amount of media consumed to manifest a spirit of this type

#### Spirit Types IDs:
hexlink:item, hexlink:block, hexlink:entity, hexlink:potion


## Spirit Extractors
```
root
 ├─ success_rate: Float
 ├─ soul_count: Int
 ├─ extraction_media_cost: Int
```
#### success_rate:
Between 0 and 1, the chance of an extraction into a tablet to succeed.

#### soul_count:
Minimum 0, the number of soul extracted from one target into a soul bag 

#### extraction_media_cost:
The amount of media needed to extract a spirit

#### Extractor Types IDs:
hexlink:item, hexlink:block, hexlink:entity, hexlink:potion, hexlink:everything


## Tags
#### Item Tag: hexlink:not_extractable
These item cannot be extracted into an item tablet or a block tablet for block items
#### Entity Tag: hexlink:not_extractable
These entities cannot be extracted into an entity tablet
