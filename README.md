# Azure-Cloud

A responsive website for Azure-Cloud, an Azure consultancy based in Scotland. It is built with plain HTML, CSS and JavaScript, with no build step or framework dependencies.

## Preview locally

Open `index.html` in a browser, or serve this directory with any static web server.

## Publish with GitHub Pages

1. Push the repository to GitHub.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.

The site will be published at the Pages URL shown in repository settings. If you use a custom domain, configure it in Pages settings and add the DNS records GitHub provides.

## Connect the contact form

The contact page uses Formspree to receive submissions from this static site; no email credentials are exposed in the browser. Its endpoint is configured in `contact.html`.

Set the notification recipient in the Formspree account associated with the endpoint, then submit a test enquiry and confirm it arrives.

## Privacy

The privacy notice describes the contact form and third-party website services, with the supplied privacy contact and one-year enquiry retention period. Ensure enquiries are deleted within that period from the Formspree account, email inbox and any other copies. Review the notice against actual business practices and applicable UK data-protection requirements, and update it whenever those practices change.

## Search visibility

The pages include page-specific titles and descriptions, canonical URLs, social-sharing metadata and structured organization information. `robots.txt` allows crawling and points to the XML sitemap.

After publishing, add the site in [Google Search Console](https://search.google.com/search-console/about), verify ownership, and submit `https://www.azure-cloud.uk/sitemap.xml`. Discovery and ranking are not immediate or guaranteed. A custom domain is preferable for a lasting business presence; if one is added, update the canonical URLs, structured data, `robots.txt` and `sitemap.xml` to use it. Add accurate contact/location details and useful, original case studies as the business grows. Never publish a residential address unless you intend it to be public.

The YouTube channel is linked from both page footers and listed as an official profile in the homepage organization metadata.

Review Formspree’s current plan, privacy and data-retention terms before using it to collect personal information. The site loads its heading fonts from Google Fonts and uses system font fallbacks if they are unavailable.