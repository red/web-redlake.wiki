# WIP - DO NOT SPEND TIME READING OR COMMNENING YET.

The goal of this page is to list and describe the people, processes, assets and services we use. We want to make these resilient, as currently most things are in silos. We'll also have to add some organizational structure.

### - feature, process, .... buddy for resilience

The feature buddy process is designed as followed. On any given resource two people are responsible: the owner and the buddy.
The owner knows all inside-out. THe buddy knows the larger picture and is involved in any major change. That way, when the owner is gone (holiday, hit by a bus, off-boarded suddenly) the feature buddy can quickly determine the problem area and zoon, pulling in resources as needed. The goal of this process is a) resiliency b) as light a load as possible for the feature buddy.

We may want to version assets if possible as well.

## assets

What is the difference between these two?
- asset site design 
- all things describing the overall design of the site, including it growth path.

What is the difference between these two?
- asset shop architecture 
- all things payment flow on our site/end

Ah, I think the first of each "two" is supposed to be a sub-header.
- asset code
- All code relating to DiaGrammar. We may split this into "modules", like parse area, input, canvas, menu, export etc.

- asset docker dev images
- for the website flow we are using docker images via docker-compose. Hard part because we are doing some clever DNS work and the docker-compose YAML have the website's cert in it

- asset static site
- all things Hugo

## services used (SaaS)

- paddle
- who manages the contacts about the services with Paddle. 
- Paddle backup (2checkout?)
- mailgun
- G Suite
- Telegram -- Backup tool in case of service disruption or similar issues? So the team van always communicate.
- Notion (EOL, need replacement)

## processes

- deployment process
- how do we deploy various parts of the site, where to, etc
- EV code signing EXEs
- process updates
- time/financial management
- security processes (web certs, ssh keys etc)
- customer support
- license recovery support

## people assets
- who is part of the team, what is our churn?
- onboarding for (part) of the project.
- offboarding (limiting access).
- people leave fairly suddenly. How to deal with that?

------------------------------------------------------

# DiaGrammar (App)

## Showstoppers

- (what) (who)

## TBD

- (what) (who)

## Code

- Toomas, with support from Qingtian for Red fixes.
- ?? Backup dev

## Licensing Code

- Done. 
- Uses https://orders.redlake-tech.com/validate.rsp

## Build

- TBD Define what goes into a release (examples, metagrammars, other files) (Toomas & Gregg)
- TBD Lock down format (Single EXE, self-extracting zip, zip) (Toomas & Gregg)
- We can do the first release manually, but then should write a script to automate it.  (Toomas & Gregg)


## Code Signing

Ready.

- Gregg, backup person will need a hardware key. See code-signing repo for details.
- https://github.com/Redlake-Tech/code-signing


## Deployment

- ?? Does the release just go to Paddle, or somewhere on our server?
- ?? We should maintain an historical archive. Where?
- ?? Who does this?

- ?? What is the flow
-- Call for freeze, test (Gregg)
-- Sign off on a build of the EXE (Gregg, Toomas)
-- Gregg signs the EXE (Gregg)
-- Build a deployment package (Gregg or Toomas)
-- Test package/installer outside web flow (All)
-- Upload package/installer (?? Who?)
-- Write release announcement for web site.

# Server/API/Shop

- https://github.com/red/web-redlake-shop
- APIs are served by Cheyenne
- @Warp handles it all right now

## Showstoppers

- (what) (who)

## TBD

- (what) (who)


# Web Site (Redlake DiaGrammar pages)

- https://github.com/red/web-redlake

## Showstoppers

- (what) (who)

## TBD

- (what) (who)


## Design

- Done

## Static Content

- TBD Gregg to complete

## Dynamic Content

- ?? Blog entries, tutorial videos, examples
- Videos to go on a YouTube Channel, not in the site repo
- !! Gregg to set up Redlake YouTube channel
- Maarten

## Shopping Cart Integration

- !! Gregg to get Redlake account set up with Paddle (needs site to be ready)


## Deployment

- TBD change to deploy from Master, not Shop branch.


## Hosting and Admin

- GSuite
- Email addresses: support@redlake-tech.com, noreply@redlake-tech.com, sales@redlake-tech.com, diagrammar@redlake-tech.com (Maarten or Will, are these all correct, and where do we manage creds?)
- Docker (where does it run, who has keys?)

## Showstoppers

- (what) (who)

## TBD

- (what) (who)


# Shopping Cart

## External Services

- Paddle.io

## Server Integration


# Licensing

## Showstoppers

- (what) (who)

## TBD

- (what) (who)


## External Services

- None

## Server Side

- https://orders.redlake-tech.com/validate.rsp

## Client Side

- DG hits https://orders.redlake-tech.com/validate.rsp
- Key stored locally. 

# Team

- Gregg (PM)
- Toomas (App Lead)
- Maarten (Glue, Marketing)
- Will (Server, Admin)
- Adam (Web)
- Bolek (Web, test)
- Endo (Test)
- Qingtian (Red)
