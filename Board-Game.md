Information about board games.

# Database information

* `TBG_ID` - unique ID, automatically generated when a new page is added.
* `TBG_slug` - slug for internal use. Automatically generated.
* `TBG_picture` - url for the game's picture uploaded in database.
* `TBG_picture_cover` - url the game's cover picture uploaded in database.

# Board Game general information

* `TBG_name` - English name (optional)
* `TBG_name_th` - Thai name (optional). Will be a primary name if English name is null.
* `TBG_released` - year released (AC).
* `TBG_player_min` - the minimum number of players.
* `TBG_player_max` - the maximum number of players.
* `TBG_playtime_min` - suggested minimum playing time.
* `TBG_playtime_max` - suggested maximum playing time.
* `TBG_description` - English description
* `TBG_description_th` - Thai description

# Relational information

* `Type_ID` from `Type_Relation` list of types.
* `Category_ID` from `Category_Relation` - list of categories.
* `Mechanics_ID` from `Mechanics_Relation` list of mechanics.
* `Designer_ID` from `Designer_Relation` - list of designers.
* `Artist_ID` from `Artist_Relation` - list of artists.
* `Graphicdesigner_ID` from `Graphicdesigner_Relation` - list of graphic designers.
* `Publisher_ID` from `Publisher_Relation` - list of publishers.
* `Shop_ID`, `Shop_playable` and `Shop_buyable` from `Shop_Relation` - list of shops where you can play of buy the game.
* `Content_ID` from `Content_Relation` - list of contents related to this game.
* `Event_ID` from `Event_Relation` - list of events where this game was featured.