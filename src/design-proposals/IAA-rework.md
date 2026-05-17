# Internal Affairs Agents rework

| Designers | Implemented | GitHub Links |
|---|---|---|
| Dusty_Plant| :x: No | TBD |

## Overview
The design changes described in this document rely heavily on the implementation of the union system detailed in <https://github.com/funky-station/docs/blob/main/src/design-proposals/unions.md>.

The features outlined in this document aim to give IAAs a spiritual successor that has a similar role, taking into account the addition of union leaders and all the changes in SOP enforcement they entail.

## Background
The implementation of unions in the game will change the relationship between crew and SOP dramatically.
Following SOP will be as much in the interest of crew as it is for NanoTrasen, with union leaders being given the responsibility of enforcing it within their team, and department heads given more of a "paper pusher" identity, ensuring they can enforce SOP within their department more efficiently.
With these changes, IAAs are put in a bit of an awkward spot, with union leaders and command also enforcing SOP within departments.
Hence, this document will change the IAA identity from that of strict SOP enforcers to NT propagandists that only really want to enforce the parts of SOP that ensure profit quotas are met, at the same time adding more things for them to do to ensure players do not feel useless or redundant.

## Features to be added

### The Community Outreach Officer
IAAs become Community Outreach Officers or COOs. This new title gives them a more friendly vibe which is more faithful to their new duties.
COOs are essentially NT propagandists, putting up propaganda posters on the walls of the station as well as removing ones that feel anti NT if they happen to spot any.
COOs will also spread the love and care nanoTrasen feels for its crew, using team building activities within departments.
Finally, COOs will be given the responsibility of enforcing the Rules of Common Life on NT stations, as well as enforcing SOP within and without departments, with the help of a ticket printer that will penalize disobedient crew. 

Addemdum: If the NT colonial law and procedure changes go through, COOs (formally IAAs) will be important for trials, playing the part of prosecution. This can be an additional duty that their SOP would outlign.

### Propaganda posters
COOs will spawn with a box of 15 NT propaganda posters and 15 Anti-union posters to stick to the walls of the station, in places they deem pertinent.
The NT propaganda posters are chosen from a random pool of pro-NT posters such as those that already spawn in maps, ideally with new ones exclusive to the COOs.
The anti union posters aim to convince crew that unions are a waste of their hard-earned money and highlight the costs and cons of unions (think Delta's or Amazon's anti union campaigns, there are lots of examples one can find online).

COOs will also want to remove anti-NT posters (it is up to the player to determine what is anti-NT) and clean anti-NT graffiti.
COOs will spawn with a space cleaner bottle for removing graffiti and a box-cutting knife for removing posters.

### The Team-Building exercises
Team-building exercises will be short events COOs can organize in coordination with department heads. 
By default, COOs will spawn with a booklet of NT approved events, such as trust falls, group singing or dancing, or donut parties (inspired by real life examples such as the cheer events done at walmart). 
COOs can also imagine their own team-building exercises that NT workers will love.
Command SOP will gain a line about complying with COO requests for team-building exercises as long as it is only once per hour.

### The Rules of Common Life
The Rules of Common Life or RCL are a small set of rules to be observed by NanoTrasen employees when in public areas such as halls, the medical bay, the cafeteria, break rooms or the library.
The RCl will not be enforcable outside of the areas defined above, and COOs cannot ticket crew for something they did not witness first hand.
This set of rules can be read in the guidebook or in game using the physical booklet COOs spawn with, that can also spawn in libraries.
Here are the Rules of Common Life:
- No littering
- No throwing things around
- No yelling 
- No singing or playing music if you are not a musician
- No running while holding a box or other container, or a sharp object
- No smoking in the library or medical bay
- No foul language
- No drinking alcohol outside of the bar
- No working while under the influence of mind-altering drugs without a prescription

COOs will be the only ones in charge of enforcing these rules, and can do so using verbal warnings and their ticketing machine.
COOs will spawn with a little red whistle they can use to alert crew in case RCL was broken.

### The Ticketing machine and fine overview computer
This part of the design relies heavily on the implementation of the company scrip system detailed in <https://github.com/funky-station/docs/blob/main/src/design-proposals/scrip.md>.
COOs will spawn with a handheld ticketing machine (roughly the same shape as the cargo appraisal tool but coloured red).
The ticketing machine allows a COO to quickly and efficiently create a fine towards a crew member by entering their name and infraction(s) in the UI, then pressing print. 
Upon printing the ticket, a new fine is created and added to a database, with its own serial number, then the crew member's scrip account is shouldered with this new fine to be paid at an ATM.
The COO can then give the ticket (containing serial number, crew name, infraction(s) and amount to pay) to the crew member as a physical representation and reminder of the fine to be paid. 
Tickets are given to crew for failing to follow SOP, or for failing to abide by the Rules of Common Life (RCL). 
The amount to pay for the fine is determined by the number of SOP or RCL rules broken by the crew member (for balance reasons, the actual amount cannot be determined until scrip is implemented).
Part of the scrip used to pay for fines goes directly to NT, and the rest goes towards a bonus shared among COOs.

COOs can keep track of fines in their CO office (formally the IA office) using the fine overview computer.
This computer lists all fines given to crew, with a tab for paid fines and unpaid fines.
All fines have the time of ticket creation listed, so COOs can determine how long it has been since a fine was issued. 
Fines can be cancelled from this computer if they have not yet been paid. Note that the computer does not require any specific accesses to operate.
Evading paying a fine is a crime, so COOs can ask security to detain crew members whose fines have not been paid in 30 minutes (this requires adding a section on fines, specifying the time limit, to space law). This is the only legal way for COOs to enforce paying for fines. 
Finally, the fine overview computer can be used to print the ticket corresponding to a fine if the original was somehow lost or a copy is needed.

### SOP enforcement
COOs will still play the role of an IAA in the fact that they will indeed still enforce SOP, using the ticketing machine if warnings are not enough.
COOs can choose to enforce the more quota-oriented parts of SOP while relying on union leaders to enforce the worker-safety oriented parts. This is not enforced mechanically and is pure RP and ultimately the player's choice.

### COO SOP
COOs will be given a simple set of SOP rules to dictate their expected behaviour.
The rules will include:
- allowing ticketing for breach of RCL if the behaviour is repeated despite a prior verbal warning
- allowing ticketing for SOP breaches if the behaviour is repeated despite a prior verbal warning and alerting the crew member's department head (HoP for civillians)
- no ticketing allowed against members of security or command
- no RCL-related ticketing allowed for something outside of the areas defined in RCL, or something not witnessed first hand by the COO
- the ability to report RCL-breaking or SOP-breaching behaviour among security or command members to the NTR
- encouraging one team-building exercise per hour per department

This is just SOP and COOs will not have to abide by these rules, it will be up to union leaders, department heads and ultimately the NTR to call out COOs in case they breach their SOP.

### Chain of command
COOs will work under the supervision of the NTR and have no real authority apart from making tickets and reports.
The NTR is free to come into the COO office and cancel a fine at any time.
COOs can still fax reports to the NTR as IAAs have done, for department audits etc, since this is purely RP and not mechanically enforced.
COOs will retain the accesses IAAs have always had, letting them enter departments but not sensitive areas such as command or deep within security.
COOs will retain their access to the CC radio channel in order to communicate with the NTR more efficiently, as well as other department channels, but will lose access to the security and command channels.

## Game Design Rationale
The current state of IAAs is fine but relies heavily on player RP with little mechanical support in game.
With the arrival of unions and union leaders, IAAs need to take on more duties and are given a new coat of paint, reinforcing their identity as goons loyal to NT.

### Seriously Silly
COOs being essentially "hall monitors' evokes a sense of ridicule, but they are capable of doing real damage to crew using the ticket system.
The Rules of Common Life are an extension of this, with crew possibly dismissing them and ending up in prison for failing to pay the fine they got for something as innocent as playing music.

### Maintaining Authenticity
A lot of COO work is based on real life behaviour one can observe in companies like Amazon or Walmart today. 
COOs reinforce the feeling of working under a paternalistic company who maintains appearances all the while caring very little for its employees.

### Maximizing Roleplay Potential (Avoid QOL slop)
The ticketing system is easy to interact with and adds a whole new way for conflict to emerge between crew. 
Team-building exercises also have a lot of RP potential with command members having to convince their team to come take part in them for morale.
Finally, conflicts between COOs and union leaders may arise thanks to the anti-union posters and differing interpretations of SOP.

### Dynamic Environment
Adding more activities to jobs on station increases variety in rounds and gives players more excuses to exercise their imagination.

## Roundflow & Player interaction
COOs will get to interact with crew often, looking for SOP and RCL breaches alike, and moving from department to department, organizing team-building exercises.
Members of the crew may physically threaten COOs into letting them off with a warning if they do not wish to pay a fine.
In general, COOs may be threatened often and could be the starting point of a revolt if multiple workers gang up on one.
The fine overview computer becomes a target for crew members who do not wish to pay for a fine. Breaking into places is a fantasy players often have; giving them an excuse to do it as catharsis is probably a good idea.

## Administrative & Server Rule Impact (if applicable)

These changes may lead to more conflict among crew, and will possibly lead to differing interpretations of SOP.
On top of that, crew may commit more unlawful acts in order to evade fines.
While this is all IC consequences, it can still lead to greater admin strain.
The difference between SOP, RCL and actual server rules has to be clear. RCL and SOP are not enforced by admins. Making sure players understand this will be important.

# Technical Considerations
Changes required:
- Waiting for the implementation of the unions system
- Changing the title of IAA into COO
- Creating multiple new poster sprites and entities
- Creating the poster box and rolled up poster item
- Giving the ability for players to put up a poster upon using a rolled up poster on a wall
- Waiting for the implementation of the company scrip system
- Creating the ticketing machine entity with its UI
- Creating the ticket entity (similar to the detective's fingerprint papers)
- Writing the contents of the RCL booklet and team-building booklet
- Adding the contents of the RCL booklet to the guidebook with its own section and a disclaimer showing these are rules to be enforced IC only
- Creating the RCL booklet and team-building booklet items
- Giving COOs their tools on spawn (posters, box-cutting knife, whistle, space cleaner, RCL booklet, Team-building booklet, Ticketing machine)
- Creating the fine system
- Making sure fines paid for give COOs part of the amount as a reward
- Adding a section in ATMs that lets crew pay their fines
- Creating the fine overview computer and its UI
- Mapping the fine overview computer into CO offices
- Changing the IA sign into a CO sign, with a different icon (possibly a smile)
- Changing the IA office beacon prototype into the CO office beacon prototype
- Adding a line to space law specifying evading fines with the time limit of 30 minutes
- Modifying IAA SOP into the COO SOP
- Modifying command SOP to encourage team-building exercises
- Modifying NTR SOP to reflect the changes from IAA to COO
- Modifying COO headsets to remove the command and security channels

COOs will keep the IAA uniform and items such as lighters, glasses etc. There will be no need for new sprites for headsets either.









