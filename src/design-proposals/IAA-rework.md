# Internal Affairs Agents rework

| Designers | Implemented | GitHub Links |
|---|---|---|
| Dusty_Plant| :x: No | TBD |

## Overview
The design changes described in this document rely heavily on the implementation of the union system detailed in <https://github.com/funky-station/docs/blob/main/src/design-proposals/unions.md>.

The features outlined in this document aim to give IAAs a spiritual successor that has a similar role, taking into account the addition of union leaders and all the changes in SOP enforcement they entail.
The NTR also gets some changes to reflect their new role and identity on the station.

## Background
The implementation of unions in the game will change the relationship between crew and SOP dramatically.
Following SOP will be as much in the interest of crew as it is for NanoTrasen, with union leaders being given the responsibility of enforcing it within their team, and department heads given more of a "paper pusher" identity, ensuring they can enforce SOP within their department more efficiently.
Furthermore, the NTR's identity will soon change to that of an outsider who just happens to have joined the shift. The IAAs will not defer to them anymore.
With these changes, IAAs need to be redefined as they gain new responsibilities and the station power structure changes.
Hence, this document will change the IAA identity from that of strict SOP enforcers to NT propagandists that only really want to enforce the parts of SOP that ensure profit quotas are met, at the same time adding more things for them to do to ensure players do not feel useless or redundant.

## Features to be added

### The Community Outreach Officer
IAAs become Employee Cohesion Officers or ECAs. This new title gives them a more defined role which is more faithful to their new duties.
ECAs are essentially NT propagandists, putting up propaganda posters on the walls of the station as well as removing ones that feel anti NT if they happen to spot any.
ECAs will also spread the love and care nanoTrasen feels for its crew, using team building activities within departments.
Finally, ECAs will be given the responsibility of enforcing the Rules of Common Life on NT stations, as well as enforcing SOP within and without departments, with the help of a ticket printer that will penalize disobedient crew. 

Addemdum: If the NT colonial law and procedure changes go through, ECAs (formally IAAs) will be important for trials, playing the part of prosecution. This can be an additional duty that their SOP would outlign.

### Propaganda posters
ECAs will spawn with a box of 15 NT propaganda posters and 15 Anti-union posters to stick to the walls of the station, in places they deem pertinent.
The NT propaganda posters are chosen from a random pool of pro-NT posters such as those that already spawn in maps, ideally with new ones exclusive to the ECAs.
The anti union posters aim to convince crew that unions are a waste of their hard-earned money and highlight the costs and cons of unions (think Delta's or Amazon's anti union campaigns, there are lots of examples one can find online).

ECAs will also want to remove anti-NT posters (it is up to the player to determine what is anti-NT) and clean anti-NT graffiti.
ECAs will spawn with a space cleaner bottle for removing graffiti and a box-cutting knife for removing posters.

### The Team-Building exercises
Team-building exercises will be short events ECAs can organize in coordination with department heads. 
By default, ECAs will spawn with a booklet of NT approved events, such as trust falls, group singing or dancing, or donut parties (inspired by real life examples such as the cheer events done at walmart). 
ECAs can also imagine their own team-building exercises that NT workers will love.
Command SOP will gain a line about complying with ECA requests for team-building exercises as long as it is only once per hour.

### The Rules of Common Life
The Rules of Common Life or RCL are a small set of rules to be observed by NanoTrasen employees when in public areas such as halls, the medical bay, the cafeteria, break rooms or the library.
The RCl will not be enforcable outside of the areas defined above, and ECAs cannot ticket crew for something they did not witness first hand.
This set of rules can be read in the guidebook or in game using the physical booklet ECAs spawn with, that can also spawn in libraries.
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

ECAs will be the only ones in charge of enforcing these rules, and can do so using verbal warnings and their ticketing machine.
ECAs will spawn with a little red whistle they can use to alert crew in case RCL was broken.

### The Ticketing machine and fine overview computer
This part of the design relies heavily on the implementation of the company scrip system detailed in <https://github.com/funky-station/docs/blob/main/src/design-proposals/scrip.md>.
ECAs will spawn with a handheld ticketing machine (roughly the same shape as the cargo appraisal tool but coloured red).
The ticketing machine allows a ECA to quickly and efficiently create a fine towards a crew member by entering their name and infraction(s) in the UI, then pressing print. 
Upon printing the ticket, a new fine is created and added to a database, with its own serial number, then the crew member's scrip account is shouldered with this new fine to be paid at an ATM.
The ECA can then give the ticket (containing serial number, crew name, infraction(s) and amount to pay) to the crew member as a physical representation and reminder of the fine to be paid. 
Tickets are given to crew for failing to follow SOP, or for failing to abide by the Rules of Common Life (RCL). 
The amount to pay for the fine is determined by the number of SOP or RCL rules broken by the crew member (for balance reasons, the actual amount cannot be determined until scrip is implemented).
Part of the scrip used to pay for fines goes directly to NT, and the rest goes towards a bonus shared among ECAs.

ECAs can keep track of fines in their CO office (formally the IA office) using the fine overview computer.
This computer lists all fines given to crew, with a tab for paid fines and unpaid fines.
All fines have the time of ticket creation listed, so ECAs can determine how long it has been since a fine was issued. 
Fines can be cancelled from this computer if they have not yet been paid. Note that the computer does not require any specific accesses to operate.
Evading paying a fine is a crime, so ECAs can ask security to detain crew members whose fines have not been paid in 30 minutes (this requires adding a section on fines, specifying the time limit, to space law). This is the only legal way for COOs to enforce paying for fines. 
Finally, the fine overview computer can be used to print the ticket corresponding to a fine if the original was somehow lost or a copy is needed.

### SOP enforcement
ECAs will still play the role of an IAA in the fact that they will indeed still enforce SOP, using the ticketing machine if warnings are not enough.
ECAs can choose to enforce the more quota-oriented parts of SOP while relying on union leaders to enforce the worker-safety oriented parts. This is not enforced mechanically and is pure RP and ultimately the player's choice.

### ECA SOP
ECAs will be given a simple set of SOP to outline their expected behaviour.
These will include:
- ticketing for breach of RCL if the behaviour is repeated despite a prior verbal warning
- ticketing for SOP breaches if the behaviour is repeated despite a prior verbal warning and alerting the crew member's department head (HoP for civillians)
- no ticketing against members of security or command
- no RCL-related ticketing for something outside of the areas defined in RCL, or something not witnessed first hand by the ECA
- the ability to report RCL-breaking or SOP-breaching behaviour among security or command members to the Captain
- Coordinate with any existing NanoTrasen Representative to run corporate cohesion events, and maintain NanoTrasen's Public Image

This is just SOP and ECAs will not have to abide by these rules, it will be up to union leaders, department heads and ultimately the NTR to call out ECAs in case they breach their SOP.

### Chain of command
ECAs will work under the supervision of the captain and have no real authority apart from making tickets and reports.
The captain is free to come into the EC office and cancel a fine at any time.
ECAs can still fax reports to the NTR as IAAs have done, for department audits etc, since this is purely RP and not mechanically enforced.
ECAs will retain the accesses IAAs have always had, letting them enter departments but not sensitive areas such as command or deep within security.
ECAs will retain their access to the CC radio channel in order to communicate with the NTR more efficiently, as well as other department channels, but will lose access to the security and command channels.

## Game Design Rationale
The current state of IAAs is fine but relies heavily on player RP with little mechanical support in game.
With the arrival of unions and union leaders, IAAs need to take on more duties and are given a new coat of paint, reinforcing their identity as goons loyal to NT.

### Seriously Silly
ECAs being essentially "hall monitors' evokes a sense of ridicule, but they are capable of doing real damage to crew using the ticket system.
The Rules of Common Life are an extension of this, with crew possibly dismissing them and ending up in prison for failing to pay the fine they got for something as innocent as playing music.

### Maintaining Authenticity
A lot of ECA work is based on real life behaviour one can observe in companies like Amazon or Walmart today. 
ECAs reinforce the feeling of working under a paternalistic company who maintains appearances all the while caring very little for its employees.

### Maximizing Roleplay Potential (Avoid QOL slop)
The ticketing system is easy to interact with and adds a whole new way for conflict to emerge between crew. 
Team-building exercises also have a lot of RP potential with command members having to convince their team to come take part in them for morale.
Finally, conflicts between ECAs and union leaders may arise thanks to the anti-union posters and differing interpretations of SOP.

### Dynamic Environment
Adding more activities to jobs on station increases variety in rounds and gives players more excuses to exercise their imagination.

## Roundflow & Player interaction
ECAs will get to interact with crew often, looking for SOP and RCL breaches alike, and moving from department to department, organizing team-building exercises.
Members of the crew may physically threaten ECAs into letting them off with a warning if they do not wish to pay a fine.
In general, ECAs may be threatened often and could be the starting point of a revolt if multiple workers gang up on one.
The fine overview computer becomes a target for crew members who do not wish to pay for a fine. Breaking into places is a fantasy players often have; giving them an excuse to do it as catharsis is probably a good idea.

## Administrative & Server Rule Impact (if applicable)
These changes may lead to more conflict among crew, and will possibly lead to differing interpretations of SOP.
On top of that, crew may commit more unlawful acts in order to evade fines.
While this is all IC consequences, it can still lead to greater admin strain.
The difference between SOP, RCL and actual server rules has to be clear. RCL and SOP are not enforced by admins. Making sure players understand this will be important.

# Technical Considerations
Changes required:
- Waiting for the implementation of the unions system
- Changing the title of IAA into ECA
- Creating multiple new poster sprites and entities
- Creating the poster box and rolled up poster item
- Giving the ability for players to put up a poster upon using a rolled up poster on a wall
- Waiting for the implementation of the company scrip system
- Creating the ticketing machine entity with its UI
- Creating the ticket entity (similar to the detective's fingerprint papers)
- Writing the contents of the RCL booklet and team-building booklet
- Adding the contents of the RCL booklet to the guidebook with its own section and a disclaimer showing these are rules to be enforced IC only
- Creating the RCL booklet and team-building booklet items
- Giving ECAs their tools on spawn (posters, box-cutting knife, whistle, space cleaner, RCL booklet, Team-building booklet, Ticketing machine)
- Creating the fine system
- Making sure fines paid for give ECAs part of the amount as a reward
- Adding a section in ATMs that lets crew pay their fines
- Creating the fine overview computer and its UI
- Mapping the fine overview computer into CO offices
- Changing the IA sign into a CO sign, with a different icon (possibly a smile)
- Changing the IA office beacon prototype into the CO office beacon prototype
- Adding a line to space law specifying evading fines with the time limit of 30 minutes
- Modifying IAA SOP into the ECA SOP
- Modifying command SOP to encourage team-building exercises
- Modifying NTR SOP to reflect the changes from IAA to ECA
- Modifying ECA headsets to remove the command and security channels

ECAs will keep the IAA uniform and items such as lighters, glasses etc. There will be no need for new sprites for headsets either.









