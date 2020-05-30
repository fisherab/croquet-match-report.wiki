Install wordpress, wordfence,  and sportspress,  and in the setup just define AC as the primary league and skip all steps except for the page creation.

Define the leagues in a tree structure such as:
- AC
    - AC Advanced A-Level League
    - AC Advanced B-Level League
    - AC Handicap
        - AC Handicap League North
        - AC Handicap League South
- GC
- ... etc   

Then in Settings/Events for the layout select only Teams, Results, Venue and Details
Under venues select Link Venues
Change the venue type to satellite

Set event results - display outcome
Time/Results format - combined
Set Event Blocks Display calendar title, display league and display season
Update

Then in Settings/teams turn off player lists

# Configure:
## Event Outcomes
Define Loss, Draw and Win as Least, Equal and Most of the Primary (which will later be set to "Games")
## Event Results
Define IGs. Games, Hoops and TPs
## Table Columns
- P = Played
- W = Win
- D = Draw
- L = Loss
- TPs = TPs(for)
- Games = Games(for) and Sort Order 2
- IGS = IGs(for)
- Hoops = Hoops(for)
- Points = Win * 2 + Draw and Sort Order 1
- Fix has Sort Order 3
## Player Metrics
- AC Handicap with variable ac
- GC Handicap with variable gc
- Username "This field should be set only for those players registered on this website and who can login."
## Event Specs
- Away Captain
- Home Captain "The captain of the home team who must approve the results"





