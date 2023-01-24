We like jorani, and we wanted more features, such as handling home office, sick leave, etc :)

So we forked the repository, and added them. :)


### Features
**1. new leave types**:
- home office (should be requested + accepted, weekly limit can be defined to each user, but it doesn't decrease paid leave days)
- sick home office
- sick leave
- work at external location (it may have an extra input: the name of the location)

There new leave types can be defined by new leave type properties (new columns in 'types' table):
 - nodeduction: This type is independent from employee\'s paid leave (e.g. home office, sick leave, etc). This type of leave doesn\'t decrease days off.
 - noapproval: this type needs no approval (e.g. working in an external location)
 - etc (more in sql/types_patch.sql)

**2. calendars**

Leave type can have color which is used in calendars (defined by admin), and their state got icons (not colors)

**3. tabular calendar at acceptation**

managers can see their department leaves when they accept/reject a leave.
So (s)he has an overview about the leaves of the whole team, tabular calendar can be seen.
