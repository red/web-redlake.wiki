# DiaGrammar (App)

## Showstoppers

- (what) (who)


# App sales flow


## Code

- Toomas, with support from Qingtian for Red fixes.
- ?? Backup dev - let's park this until after release until we know better what's next.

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
- who: Toomas, backup Maarten, Gregg


## Deployment

- Releases get uploaded to Paddle and get a product ID. The product and vendor id are used in the webshop pages to get to the right prododuct
- ?? We should maintain an historical archive. Where? Same goes for videos, and whole website. We need a file storage service for that, I think. Dropbox/OneDrive like
- ?? Who does this? And WHEN do we do this. I'd say, the who is less important. When: every dot release for exe, website we'll need to determine, videos - Maarten
- ?? What is the flow
-- Call for freeze, test (Gregg)
-- Sign off on a build of the EXE (Gregg, Toomas)
-- Gregg signs the EXE (Gregg)
-- Build a deployment package (Gregg or Toomas)
-- Test package/installer outside web flow (All)
-- Upload package/installer (?? Who?) - redlake account owner == Greg, backup Maarten
-- Write release announcement for web site. ??Who??

# Server/API/Shop

- https://github.com/red/web-redlake-shop
- APIs are served by Cheyenne
- @Warp handles it all right now
- ?? where are the Dockers deployed
- ?? who handles the email addresses in GSuite, like sales@
- ?? are the emails complete


## Showstoppers

- Static website: video in place of image
- Static website, link to order page in stead of red-lang.org
- the final order page hangs on the "spinner" (Adam, Will)
- redlake-tech.com paddle.io account (Gregg)
- ??we have not given any ideas about the showstopper account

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
