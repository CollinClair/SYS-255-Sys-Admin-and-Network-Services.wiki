Schema - Like a plan
OU (Organizational Unit) - Graphical Response that displays a structure. Branches of a Tree
SID (Security ID's)500 = Admin, 501 = Guest
1 Domain Admin Per Domain, Regardless of Parent Child Relationship or not
1 Account that rules over all Domains/Domain Admin accts. Enterprise Admin.
Domain has 2 Group Policies by Default (Default Domain Policy, and Default Domain Controller Policy)
Group Policy Objects (GPOs) area assigned to OUs that contain users or computers in them
GPOs are applied with computer settings prior to logon screen, and user settings after users log on

gpedit :edits group policy on a local machine
gpresult /r displays applied group policy objects
rsop.msc (Resultant Set of Policy): displays applied group policy settings graphically
