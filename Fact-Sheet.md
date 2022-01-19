1. **What is the issue?**

Many websites hosted by a combination of [Cloudflare](https://cloudflare.com) and [GitHub Pages](https://pages.github.com) are getting blocked in India for no reason.

2. **Why is this important?**

Website blocks in India are already quite opaque. See [this page from sflc.in](https://sflc.in/timeline-website-block) for examples. Airtel blocking these pages in India without any justification or court-orders makes that even more so.

3. **Who is blocking these websites?**

A few important facts about these websites:

- The sites are hosted by GitHub Pages (in the US).
- The site owners use a service by Cloudflare to make these sites faster. Cloudflare does this by serving you a fast-local copy from a nearby data center. Cloudflare has [7 such locations in India](https://www.cdnplanet.com/geo/india-cdn/).
- Some of these locations use an Airtel connection, similar to how any business in India would connect to the internet via Airtel.

For a lot of such websites, Airtel is blocking the connection that Cloudflare makes to GitHub Pages and instead serving a block page.

4. **I opened some of the sites in the list, and they opened for me**

The site is only blocked some of the time, and this only happens on _some of the 7 cloudflare locations in India_.

5. **How are we sure that there aren't any court orders**?

This is a reasonable guess, based on how even single page websites such as reactcommunity.org are blocked.

6. **Why is Airtel blocking these sites?**

This is very likely caused by a mis-configuration at Airtel end, where they're blocking all connections to GitHub Pages.

7. **How long has this been going on?**

Airtel has been blocking other sites on Cloudflare for several years (such as [this case](https://medium.com/@karthikb351/airtel-is-sniffing-and-censoring-cloudflares-traffic-in-india-and-they-don-t-even-know-it-90935f7f6d98#.qhz2i0zf7)), but the GitHub Pages specific block seems to have been noticed over the last few years - we don't have an exact date.

8. **How many such sites are impacted**?

Probably in the hundreds. This is especially impacting the developer community in India. Our current list is almost at 50 verified cases.

9. **What can Cloudflare do about this**?
  -  Since Cloudflare is partnering with Airtel, they need to talk to Airtel and get them to fix their configuration. 
  - Publish a transparency report detailing the impact (number of websites) and duration of the issue.

10. **What can Airtel do about this**?

Fix their mis-configured block and provide an explanation to the DoT on what went wrong.

11. **What can GitHub do about this**?

Not much.

12. **What can the Parliament do about this**?

Quoting recommendations [from the Internet Freedom Foundation](https://internetfreedom.in/website-blocking-orders-2021/):

>- That MeitY in coordination with DoT may institute a proactive process through an online portal for disclosures of website blocking orders.
>- That when DoT and MeitY receive a court order requiring them to block a particular website, URL or application, a copy of the relevant court order be disclosed as well.
>- That this disclosure be made on a quarterly basis to ensure transparency in the issuance of these orders as well as to ensure that over-broad censorship of online speech is curtailed.

13. **How do I get notified of any updates?**

You can watch this repository for any releases (`Watch->Custom->Releases->Apply`):

![](https://i.imgur.com/y907e3r.png)

Or follow [@captn3m0](https://twitter.com/captn3m0) on Twitter.