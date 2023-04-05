'''mermaid
flowchart TD
MKC[Make.Cases]
  MKP[Make.Posts]
  MKV[Make.Videos]
  MKL[Make.Links]
	ATPCI[Airtable.PC.Intake]
	ATPCC[Airtable.PC.Cases]
	WPL[PlanetCassandra.Blog.Live]
	WPS[PlanetCassandra.Blog.Stage]
	WPE[WPEngine.Push]
	YTP[Youtube.Playlist]
	USF[User.Submission.Form]
	LV[Cassandra.Link]
	RSS1[Blogs..]
	RSS2[Sites..]
	RSS3[Stack Overflow..]
	TTRSS[Cassandra.Link.Feeds]
	PCL[PlanetCassandra.Site.Live]
	ECP[Events.Calendar.Plugin]
	MU[Meetup]
	EV[EventBrite]
	RSS1 & RSS2 & RSS3 -- Automated --> TTRSS
	MU & EV --OnDemand--> ECP
	USF --> ATPCI -- Approval #1 -->  MKC & MKP & MKV & MKL
	MKC -- OnDemand TEST--> ATPCC
	MKP -- Manual --> WPS
	ECP -- OnDemand --> WPS
	WPS -- Manual --> WPE --> WPL	
	MKV -- Manual --> YTP
	MKL -- OnDemand DEV --> LV
	NF[Netlify.Gatsby.Build]
	ATPCC --Approval #2--> NF -- Manual --> PCL    
    LV & YTP & WPL & TTRSS --> NF
'''