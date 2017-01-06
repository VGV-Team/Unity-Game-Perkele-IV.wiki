##### Comment all appropriate functions with /// which will then generate XML, or at least write a comment

Every variable entering to the function should be checked for valid data, before calling other functions the data should be validated

Set NavAgent priority to avoid object bumping around when colliding. (Lower priority can't be moved by object with a higher one iirc)

Enemy visibility raycasting works from their 'collider.y - <constant>'. This may not be ideal. This is because models are conviniently set up so that y=0 means they are nicely on the ground...

#### Item equipping

Right now, right hand has a "TemplateSword" object (besides normal "Sword") that holds the base/default transform offsets for the sword. When the Equip button is pressed the EquipItem(Item) method is called inside PlayerScript. The script sanitizes the item (removes colliders etc.), finds the currently equipped Sword, renames it to SwordOLD (TODO: delete), copies transform values from TemplateSword to the new Sword, disables old sword and finally enables the new sword. There are also some offsets hardcoded in the method for better sword positioning.