# WIP - DO NOT SPEND TIME READING OR COMMNENING YET.

The goal of this page is to list and describe the people, processes, assets and services we use. We want to make these resilient, as currently most things are in silos. We'll also have to add some organizational structure.

### - feature, process, .... buddy for resilience

The feature buddy process is designed as followed. On any given resource two people are responsible: the owner and the buddy.
The owner knows all inside-out. THe buddy knows the larger picture and is involved in any major change. That way, when the owner is gone (holiday, hit by a bus, off-boarded suddenly) the feature buddy can quickly determine the problem area and zoon, pulling in resources as needed. The goal of this process is a) resiliency b) as light a load as possible for the feature buddy.

We may want to version assets if possible as well.

### - asset site design 
- all things describing the overall design of the site, including it growth path.
### - asset shop architecture 
- all things payment flow on our site/end
### - asset code
- All code relating to DiaGrammar. We may split this into "modules", like parse area, input, canvas, menu, export etc.
### - asset docker dev images
- for the website flow we are using docker images via docker-compose. Hard part because we are doing some clever DNS work and the docker-compose YAML have the website's cert in it
### - asset static site
- all things Hugo
### - asset deployment process
- how do we deploy various parts of the site, where to, etc
- EV code signing EXEs
### - people assets
- who is part of the team, what is our churn?
### - process updates
- updates of all the processes described here.
### - process release
- as above, but release of updates to processes
### - process feature management
- think of this as product line management.
### - services docker runtime infra
- where do we run our Docker images, who has access, and what are thresholds to potentially change? 
### - services paddle
- who manages the contacts about the services with Paddle. 
- Paddle backup (2checkout?)
### - services comms: Telegram
- If Telegram is down or out, what's the backup comms infra?
###  process: financial management
- who asks Paddle for a payout once we are above $100, and how frequent?
###  asset: view on transactions
- who can view the transactions we have done - even if only via a DB viewer
###  asset: smtp service
- we need to send emails, we need a smtp service (we have one). Backup? Who manages that?
###  process: license recovery
- who's in charge of (the code for) license recovery, as well as customer support
###  process: license validation
- who's in charge of (the code for) license validation, as well as customer support
###  onboarding
- what is our onboarding process. Should be quick yet complete and focussed on the job aera. Who manages that?
### offboarding
- People leve, who blocks all their access. How do we leave with sudden leaves?
### security processes
- What are aour security processes around accounts (GSuite), website certs, ssh keys etc? Who checks that?
