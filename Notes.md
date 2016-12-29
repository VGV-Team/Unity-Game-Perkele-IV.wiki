##### Comment all appropriate functions with /// which will then generate XML, or at least write a comment

Every variable entering to the function should be checked for valid data, before calling other functions the data should be validated

Set NavAgent priority to avoid object bumping around when colliding. (Lower priority can't be moved by object with a higher one iirc)

Enemy visibility raycasting works from their 'collider.y - <constant>'. This may not be ideal. This is because models are conviniently set up so that y=0 means they are nicely on the ground...