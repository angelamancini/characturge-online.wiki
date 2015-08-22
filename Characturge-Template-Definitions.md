# Characturge Template Definition
### _Taken from the help file from Characturge 2.01_
User-programmable templates are the most unusual, powerful, and complex feature of VtMChar and Characturge.  The definition language 
is based on that used in the old Windows 3.X .INI profiles, so those familiar with .INI files and the VtMChar 1.X .INI file in particular should find 
the syntax fairly easy to deal with.
However, understanding and using this language is only necessary in order to create or modify templates for new character types.  No 
knowledge of it is needed to use templates that have already been written.  Consequently, this is not going to be an extremely user-friendly 
description. 
Note that Characturge 2.X and VtMChar 2.X introduce a new Array mechanism.  This is not yet documented because it's somewhat 
complicated and I haven't had time to do it yet.  If you want to change the Arrays, follow the examples in the templates. 
Also note that VtMChar adds extra template-dependent processing.  This logic depends on certain template properties, so the following 
rules must be adhered to for template creation: 


* VtMChar templates must always call the Advantages section by that name, though it can occur in any position but the first.
* The third column of the Advantages section should not be altered in any way.  
* The second column of the Advantages section is expected to hold Backgrounds.  Any Trait in the column called Generation will 
control the Generation.
* The first section (General) must always be of the General type
* Column 2 row 3 of the first section is expected to hold the Clan.
* Column 3 row 1 of the first section is expected to hold the Generation.


The file is divided into sections which begin with a name in  square brackets like [Template].  Each section has entries of the form Entry
=data.  The section ends at the beginning of the next section or at the end of the file.  Example:

```
[Template]
Title=Sphinx:
Subtitle=the Riddling
Segment1=Abilities
SelectionLists=Riddles

[SelectionLists]
Riddles=Morning/noon/evening,Golden treasure,Four legs and flies

[Abilities] 
Groups=Physical,Rhetorical,Rational

[Physical]
Type=Slots

Number=4
Traits=Strength,Agility,Stamina,Speed
```

The Template section must always be present.  The following entries are defined for this section:


Entry	Description	Default	Min	Max	Nec

**Title**: the title of the character sheet. Example: `Blank`			
**Subtitle**: the subtitle. Example: `the Blanking`			
**Description**: a short description (a few words) which appears on the status line to indicate the currently selected template (not character). If left blank, it uses the Title entry.			
**Stage**: The Stage entry determines whether the character is in the initial, freebie, or experience stage. Initial Stage: 0. Freebie Stage: 1. Experience Stage: 2. This entry _must_ be in the template
**Segment1**: the name of the first trait segment. There must be at least one Segment.
**Segment2**: the name of the second trait segment.		
**SegmentN**: the name of the Nth trait segment.			
**SelectionLists**: names of selection lists.		

SegmentN entries will be read one by one until the next expected segment entry is not found.  For example, if Segment1, Segment2, 
and Segment4 entries appear, only the first two will be read.  Their order is not significant. In general, the order of entries within a section 
does not matter.

Trait segments are groups of traits on the character sheet,  Segments will be displayed separated by a horizontal line across the page.  

Segment1 appears under the titles, Segment2 appears under Segment1, and so on.   Only the Segment1 entry is required.

The values given to the SegmentN entries are names of the trait segments which constitute the character sheet.  The names also identify the sections in which information about the corresponding segment will appear.  For instance, in the example above, the first segment is given the name  "Abilities", so the entries defining the Abilities segment will appear in that section. 

SelectionLists gives the names of Trait selection lists that can be used in the template.  The lists themselves are defined in the [SelectionLists] section. 

The [SelectionLists] section contains entries which have the same names given in the SelectionLists entry of the Template section. 

If SelectionsLists=MoonPhases,Heresies [SelectionLists] entries might be
```
MoonPhases=New,Crescent,Half,Gibbous,Full
Heresies=Albigensian,Arian,Hussite,Jacobite,Nestorian,Paulican,Waldensian
```
The following entries are recognized in a segment information section:

**ShowHeading**: show the segment name as a heading or not. Show: 1, Hide: 0
**HasPriorities**: do the control groups have different dot priorities? Yes: 1. No: 0. Default: 1	
**DotsAvailable**: the number of dots available for initial placement for the whole segment (overrides DotsAvailable for individual groups if not 0). Default: 0.		
**Groups**: names of the control groups	(none)	0	2	* (3)

The Groups entry specifies names for each trait group.  Currently, the number of trait groups is always exactly 3.  These are the groups of related traits which appear in each column of the trait segment.  As might be expected, each group gets a section of its own using the name given in the groups entry.  Thus if we have Groups=Physical,Mental,Social there will be sections called [Physical], [Social], and [Mental] 
specifying information about each trait group.

Trait groups have the most complex information structures associated with them. Many entries are recognized (entries with stars are not normally to be used in templates or set by the user):


Entry	Description	Default	Min	Max	Nec
Type	the type of traits in this group	(none)			*
Number	the number of traits	(none)	0	10	*
Traits	the names of the traits	(blank)			
TraitLists	names of SelectionLists to be used for Trait names	(none)			
ValueLists	names of SelectionLists to be used for Trait values	(none)			
FreebieCost	the freebie point cost of each dot or trait	0	0	100	
ExperienceNewCost	the experience point cost for each new trait	0	0	100	
Values	the current value for each trait, number or text, depending on type	0 or (blank)	0	10	
Links	derive value from specified traits	(none)	NA	NA	
InitialLinks	derive initial-stage value from specified traits	(none)	NA	NA	
FreebieLinks	derive freebie-stage value from specified traits	(none)	NA	NA	
ShowHeading	show the group name as a heading or not	0	0	1	


and some that are used only with dot-valued traits:


Entry	Description	Default	Min	Max	Nec
MaxValues	the maximum possible value for each trait	(none)	1	10	*
StartValues	the starting value for each trait	(none)	0	10	*
InitialValues	the values for each trait in the initial stage	0	0	10	
FreebieValues	the values for each trait in the freebie stage	0	0	10	
ExperienceValues	the values for each trait in the experience stage	0	0	10	
HasBoxes	display boxes under BoxedBigDot traits (number displayed is the same as the current value)	0 or (blank)	0	1	
HasDots	display dots under BoxedBigDot traits	0 or (blank)	0	1	
ExperienceDotCost	the multiplier for the experience point cost of each dot	0	0	100	
DotsAvailable	the number of dots available for initial placement	0	0		



Type is the most important entry.  It must always be present.  The following types are recognized:


Type Entry Data	Trait Type Description
Type=Dots	Basic dot controls.  Trait name appears to the left of the dots.
Type=BigDots	Larger dot controls.  Trait name appears above the dots.
Type=BoxedBigDots	Same as BigDots, only boxes can appear under filled dots.  The boxes and the dots can be turned off and on for individual Traits in the HasBoxes and HasDots entries.
Type=Slots	Single trait name only
Type=DoubleSlots	A trait name on the left, and another trait name in the middle
Type=Merits	A trait and a freebie total modifier.
Type=Health	A name, a modifier, and a box.  Health check boxes with definable labels and numbers
Type=Circle	Traits and a circle of 20 boxes.  The first trait appears right above the circle, the second below it.  Only two traits will be displayed no matter how many are defined.
Type=General	A trait name in large boldface type on the left and a text value right after it

The Number entry is also required and indicates the number of traits (really rows) that appear in the trait group.  In the case of 
DoubleSlots, there are really two traits per row, but the number parameter still just reflects the number of rows.
All trait group entries except Type, Number, ShowHeading, and DotsAvailable take compound arguments separated by commas 
like Values=1,4,3.  These correspond to the individual traits appearing on each line of the trait group.  There should be as many as the 
Number entry specifies.
Required numeric compound entries must always have at least one argument.  If fewer arguments are given than expected from the 
Number entry, the last argument given will be used to supply all the missing arguments.  For example, if Number=4 and Values=1,2,3 the 
fourth value will be assumed to be 3.

The Links entries are fairly complicated.  Links allows values for Dots, BigDots, or BoxedBigDots type Traits to be determined from the 
values of other Traits. InitialLinks and FreebieLinks are similar but only applie in their respective stages.  The link definitions for each 
Trait are separated by commas and the individual link definitions consist of separate terms added together like

Links =  (3;1;2;1)+3,,5+(1;2;2;-2)+(1;2;1;1)


Each term is either a Trait reference like (3;1;2;1) or a constant like 5.  The first number in the reference is the segment number (starting at 1), 
the second is the column number (1, 2, or 3), the third is the trait number, and the fourth is a multiplier.  In the above example, the first trait is 
set to the value of trait (3;1;2) times 1 plus 3, the second is not linked, and the third is set to 5 plus the value of trait (1;2;2) times -2 plus the 
value of trait (1;2;1) times 1. 
Traits of the type General may also be linked, but the calculated value will appear as text.  Links entries supersede InitialLinks entries. 
Starting with version 1.10, links can be made to alphabetic trait values which have SelectionLists.  The numerical value associated with such 
a trait is the index of the value in the selection list.  If the value matches no value in the selection list, it has a value of 0.  This feature can be 
fairly powerful if used cunningly.