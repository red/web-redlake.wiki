I write this document in the “I” form, me being @mbk / Maarten Koopmans.
The points in this document are what is needed to get DG out the door, and then maintain it.

As such, some are showstoppers, some are not. Never feel personally attacked when reading 
this. These are open points, and if you have a lot (like @8x8 ) it just means you did a lot of
high quality work. I put names behind every point, but these are my best guesses. Gregg will need to 
review them and assign and prioritize. I alos guessed the status (done, showstopper, TBD after launch).



- Webshop flow

Do we have a working webshop flow that is extensively documented (i.e. which kind of Paddle payment option we use, what happens on each page in terms of logic and passing information to the next page). 

Status: showstopper. The final download hangs, every page has "Use coupon code 3F8063B8 for testing!!!" still on it. We should write down the coupon code and clean that up. Also, (because of hang) no langding page and no welcome email.

People: Adam, Will

- Vue

Is it documented how we use Vue?
Does more than one person how to make changes?

Status: critical, no showstopper.
People: Adam (don't get hit by a bus), maybe Bolek as secondary (needs to be taught quickly)

- RSP - how to write one.

RSPs do not seem to work on my local host. Adding a simple `hello.rsp` with as code `<% println [ "hello DG " ] shows a blank. Though I'm up to date with master all other RSP give an error page locally. Is there a relationship between Vue, RSP and API? Has that been documented and verified?

Status: showstopper. Even if only I have problems, the setup is not stable/documented enough to be stable. INterplay RSP-Vue-API **must** be documented before release in case we need post-release quick changes, which is often the case. It also offers resilince.

People: Will, Adam

- API service / webhook
Works but could use documentation. If we get RSP working it would be nice to have a RSP
locally that simulates sending to the webhook. That way, we can test the webhook (or alert)
locally when making changes.

People: Will, Bolek after docs as backup
Status: OK, but we can only see that once the shopflow works. Note: no zipcode field, while that's being asked. Same for address.
Why not use Cheyenne from the S~DK so we can validate the alert signature?

- license recovery management

Server api seems done, but needs integration in DG

Status: Showstopper, no docs
People: Will, Bolek as backup after explanation docs, Toomas

- Docker: where do we run it, how does the DNS/IP work together with localhosy?
Needs mainly docs. And where do we run it
People: Will
Status: needs secondary 

- G Suite do we have all the generic email addresses setup. We have @noreply and @sales
Needs @support
Status: no showstopper, easy to clean up
People: Maarten, ?

- Hugo: no showstopper, but AFAIK we have no expertise. So we can add content, as long as we don’t want to fiddle with themes etc. Can be fixed post-release.

People: -
Status: critical.

- Docker: compose files under version control, but…. we have certs ther iirc.
Not a show stopper, but more a task. Will obviously needs to be involved, but it'd
be good to involve 1-2 others.

- Paddle: redlake-tech account
Title says it all.
People: Gregg

People: Gregg, after we have it Maarten as backup
Status: showstopper

- social media presence: which ones, update frequency, who makes content

People: Maarten, who'd like a feature buddy. Bolek? Toomas?
Status: after release

- tutorial videos - how far do we want to take that?
Question for Toomas, Gregg and Maarten

- Watermark
Work in progress
Status: showstopper
People: Toomas, Gregg

- signed exe
status: done (https://github.com/Redlake-Tech/code-signing)
People: Gregg. Needs secondary

- setting up Redlake-tech Paddle 
Status: show stopper
People: Maarten, Gregg

Examples: 
We have tests, but no things explicitly marked "Examples". We need to get som tests or write some examples.
Then apply some polish by adding it as menu item under help (at the top).

Status: no showstopper, but makes the product more usable
People: Toomas, Gregg(?), ....

Paid customer support: after release. Page + email for starters

What's notable is that Will has too much on his plate, so Gregg will need
to assign people who take load off, and make it a more balanced and resilient
set of tasks. Especially since Will sometimes is not available (which he should
be able to be).

Please review this list, add what's missing, update statuses, or make suggestions
in the people area. Let's win.
