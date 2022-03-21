# Ship actions (trade/exchange (with warehouse), attack, escort/follow, patrol, move by waypoints, sell ship, self-destruction)

- UI menu for all actions
- trade/exchange: trade or exchange cargo with a warehouse in range (depending on who's the warehouse belongs to)
- attack action: shoot in intervals when in range, make the other ship take damage and sink it if no HP left (similar for buildings at coast)
- escort/follow action: follow/protect the selected ship, attack anyone who attacks the escorted ship. If several units are escorting the ship, make them take a reasonable group formation around it. 
- patrol action: put two or more waypoints to visit repeatedly
- move by waypoints: to avoid dangers, go by a specifically defined route 
- sell ship: sell ship for a fixed price or put it on an auction(?)
- self-destruction: play a nice sink animation and remove the ship afterwards

The current A* navigation needs some work as well - make ships aware of each other, so they don't overlap a tile and can push themselves away if necessary (for example to reach a warehouse in a tight spot)
