## Release and responsibilities

### Me-form
I write this document in the “I” form, me being @mbk / Maarten Koopmans.
The points in this document are what is needed to get DG out the door, and then maintain it.

As such, some are showstoppers, some are not. Never feel personally attacked when reading 
this. These are open points, and if you have a lot (like @8x8 ) it just means you did a lot of
high quality work. I put names behind every point, but these are my best guesses. Gregg will need to 
review them and assign and prioritize. I alos guessed the status (done, showstopper, TBD after launch).

### Work products

This work describes a lot of outcomes of work products, our work products itself. I want to point out
that a work product is **done** there's also documentation that:
* describes the function of the work product 
* which other components connect to (or the outer world). Including request/response etc 
* **How** the work product works, in such a manner that any team member reading that section can step
in and take over. We need resilience

### Webshop flow

Do we have a working webshop flow that is extensively documented (i.e. which kind of Paddle payment option we use, what happens on each page in terms of logic and passing information to the next page). 

Status: showstopper. The final download hangs, every page has "Use coupon code 3F8063B8 for testing!!!" still on it. We should write down the coupon code and clean that up. Also, (because of hang) no langding page and no welcome email.

People: Adam, Will

### Vue

Is it documented how we use Vue?
Does more than one person know how to make changes?

Status: critical, no showstopper.
People: Adam (don't get hit by a bus), maybe Bolek as secondary (needs to be taught quickly)


### RSP - how to write one.

RSPs do not seem to work on my local host. Adding a simple `hello.rsp` with as code `<% println [ "hello DG " ] %> shows an error page.  Though I'm up to date with master all other RSPs give an error page locally. Also, is there a relationship between Vue, RSP and API? Has that been documented and verified?

Status: showstopper. Even if only I have problems, the setup is not stable/documented enough to be stable. Interplay RSP-Vue-API **must** be documented before release in case we need post-release quick changes, which is often the case. It also offers resilience.

People: Will, Adam

- API service / webhook
Works but still needs documentation:
* when to write an api
* the little api dialect
* request/response

Most is fairly obvious but having a dozen lines is much quicker, especially when onboarding.

If we get the webshow RSP working locally (or is it just me) it would be nice to have a RSP page locally that simulates sending to the webhook. 
That way, we can test the webhook (or alert) locally when making changes.

People: Will, Bolek, Maarten after docs as backup
Status: OK, but we can only see that once the shopflow works. Note: no zipcode field, while that's being asked. Same for address.
Why not use Cheyenne from the SDDK so we can validate the alert signature?

### license recovery management

Server api seems done, but needs integration in DG

Status: Showstopper, no docs
People: Will, Bolek as backup after explanation docs, Toomas

### Docker: where do we run it, how does the DNS/IP work together with localhosy?
Needs mainly docs. And where do we run it
People: Will
Status: needs secondary 

### G Suite do we have all the generic email addresses setup. We have @noreply and @sales
Needs @support
Status: no showstopper, easy to clean up
People: anyone has access to create the addresses

### Hugo: no showstopper, but AFAIK we have no expertise. So we can add content, as long as we don’t want to fiddle with themes etc. Can be fixed post-release. Might be an issue in replacing the image with intro video. Bolek?

People: -
Status: critical.

### Docker: compose files under version control, but…. we have certs ther iirc. 

Not a show stopper, but more a task. Will obviously needs to be involved, but it'd
be good to involve 1-2 others. Also the setup of orders.redlake-tech.com vs localhost
explained in the docs would be very valuable.

### Paddle: redlake-tech account
Title says it all.
People: Gregg

People: Gregg, after we have it Maarten as backup
Status: showstopper

### Social media presence: which ones, update frequency, who makes content

People: Maarten, who'd like a feature buddy. Bolek? Toomas?
Status: after release

### Marketing and Tutorial videos - how far do we want to take that?
Question for Toomas, Gregg and Maarten
Marketing video preferably on release
Status: good to have
People: Maarten, Gregg (review)

### Watermark
Work in progress. Will also need docs.
Status: showstopper
People: Toomas, Gregg

### signed exe
status: done (https://github.com/Redlake-Tech/code-signing). Docs?
People: Gregg. Needs secondary

### setting up Redlake-tech Paddle 
Status: show stopper.  We don't have a stable process for onboarding. We need to get that, and document it.
People: Maarten, Gregg

### Examples 
We have tests, but no things explicitly marked "Examples". We need to get some tests or write some examples.
Then apply some polish by adding it as menu item under help (at the top).

Status: no showstopper, but makes the product more usable
People: Toomas, Gregg(?), ....

### Paid customer support: after release. Page + email for starters

What's notable is that Will has too much on his plate, so Gregg will need
to assign people who take load off, and make it a more balanced and resilient
set of tasks. Especially since Will sometimes is not available (which he should
be able to be).

Please review this list, add what's missing, update statuses, or make suggestions
in the people area. Let's win.
