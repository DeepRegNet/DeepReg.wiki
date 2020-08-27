
# Meeting 27/08/2020

## Agenda

Presentation:

Chair: Yipeng

Minutes:

Attendance:

Yunguan Fu YF

Ester Bonmati EB

Zac Baum ZB

Shaheer Saeed SS

Yipeng Hu YH

Qianye Yang QY

Matt Clarkson MC

Alex Grimwood AG

Zhe Min ZM

Remi Delaunay RD

Nina Montana Brown NMB

Apologies:

  

Adria Casamitjana AC

Dean Barratt DB

## Updates and next tasks

| Who | Discussion Points | Next |
|-|-|-|
| Zac Baum | Main landing page Auto-releases / tagging / development milestones Paper compiles! |  |
| Ester Bonmati |  |  |
| Adria Casamitjana |  |  |
| Matt Clarkson |  |  |
| Remi Delaunay |  |  |
| Yunguan Fu | Release/Deployment Release notes Version definition Use CI for release RTD Issue and PR templates https://github.com/gogs/gogs/issues 404 links |  |
| Alex Grimwood |  |  |
| Yipeng Hu |  |  |
| Nina Montana Brown |  |  |
| Saeed Shaheer |  |  |
| Qianye Yang |  |  |
| Zhe Min |  |  |



## Minutes

YH:

-   Provides a quick summary and reiterates determination to submit to JOSS
    
-   ZB established the landing page
    
-   YF pyipi implemented
    
-   Question: any outstanding issues to be addressed before JOSS submission
    

-   A: none
    

-   Contrib folder, or equivalent, for untested code contributions is desirable
    

  

ZB:

-   Autorelease process tested yesterday
    
-   Autorelease for demos would be desirable for future development (post r1)
    

-   YH agrees, queries current availability of resources/time
    

-   Should landing page be handled in DeepReg repo, or should it have its own dedicated repo?
    

-   Separate repo is agreed to facilitate expandability and to host images etc. without bloating DeepReg repo
    

  

YF

-   Version should be 0.0.XXX until release. Post release should be 0.1.XXX. Release notes must reflect version and changes in pull requests.
    

-   Major bug fixes and additions need to be included in release notes as part of versioning
    

-   Readthedocs now hosts all documentation. Mixed rst and md files - be cautious on formatting
    
-   Tightening up on commit and pull request messages is required - to be discussed
    
-   Please flag 404 errors and any other issues spotted by raising issues
    
-   Monday - split branch into main and dev branches on Monday, with all work continuing on dev branch
    

  

EB

-   #322 assigned to 4 people, who will review and merge?
    

-   YH to review all demo and doc reviews ready for merging this weekend
    
-   EB to check
    

  

NB

-   Test rate of 98% will not affect JOSS review