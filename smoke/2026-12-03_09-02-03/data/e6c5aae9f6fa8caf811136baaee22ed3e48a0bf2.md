# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/footerLinks.spec.ts >> Footer Links Verification @regression >> TC-17: Should navigate to Send and Receive Money page with correct URL @smoke
- Location: tests/specs/ui/footerLinks.spec.ts:30:5

# Error details

```
Error: page.goto: net::ERR_CONNECTION_RESET at https://staging.funzweb.com/
Call log:
  - navigating to "https://staging.funzweb.com/", waiting until "load"

```

# Test source

```ts
  1  | // tests/specs/ui/footerLinks.spec.ts
  2  | 
  3  | import { test, expect } from '@playwright/test';
  4  | import { FooterLinks } from '../../pages/UI/FooterLinks';
  5  | 
  6  | test.describe('Footer Links Verification @regression', () => {
  7  |   test.beforeEach(async ({ page }) => {
> 8  |     await page.goto('https://staging.funzweb.com/');
     |                ^ Error: page.goto: net::ERR_CONNECTION_RESET at https://staging.funzweb.com/
  9  |   });
  10 | 
  11 |   // Main footer links – URL assertion is inside each page object method
  12 |   const footerLinks = [
  13 |     { name: 'Funz App', click: (f: FooterLinks) => f.clickFunzApp() },
  14 |     { name: 'Send and Receive Money', click: (f: FooterLinks) => f.clickSendReceiveMoney() },
  15 |     { name: 'Pay Bills', click: (f: FooterLinks) => f.clickPayBills() },
  16 |     { name: 'Savings Calculator', click: (f: FooterLinks) => f.clickSavingsCalculator() },
  17 |     { name: 'Blog', click: (f: FooterLinks) => f.clickBlog() },
  18 |     { name: 'Careers', click: (f: FooterLinks) => f.clickCareers() },
  19 |     { name: 'Reach out to us', click: (f: FooterLinks) => f.clickReachOutToUs() },
  20 |     { name: 'FAQs', click: (f: FooterLinks) => f.clickFaqs() },
  21 |     { name: 'About', click: (f: FooterLinks) => f.clickAbout() },
  22 |     { name: 'Terms and Conditions', click: (f: FooterLinks) => f.clickTermsConditions() },
  23 |     { name: 'Privacy Policy', click: (f: FooterLinks) => f.clickPrivacyPolicy() },
  24 |   ];
  25 | 
  26 |   // Main footer links: TC-16 to TC-26
  27 |   for (let i = 0; i < footerLinks.length; i++) {
  28 |     const link = footerLinks[i];
  29 |     const tcNumber = 16 + i;
  30 |     test(`TC-${tcNumber}: Should navigate to ${link.name} page with correct URL @smoke`, async ({ page }) => {
  31 |       const footer = new FooterLinks(page);
  32 |       await link.click(footer);
  33 |     });
  34 |   }
  35 | 
  36 |   // Social media links that open in a NEW TAB (all except TikTok)
  37 |   const newTabSocialLinks = [
  38 |     { name: 'Facebook', click: (f: FooterLinks) => f.clickFacebook() },
  39 |     { name: 'Twitter', click: (f: FooterLinks) => f.clickTwitter() },
  40 |     { name: 'Instagram', click: (f: FooterLinks) => f.clickInstagram() },
  41 |     { name: 'LinkedIn', click: (f: FooterLinks) => f.clickLinkedin() },
  42 |     { name: 'YouTube', click: (f: FooterLinks) => f.clickYoutube() },
  43 |     { name: 'Snapchat', click: (f: FooterLinks) => f.clickSnapchat() },
  44 |     { name: 'Spotify', click: (f: FooterLinks) => f.clickSpotify() },
  45 |   ];
  46 | 
  47 |   // Social new-tab links: TC-27 to TC-33
  48 |   for (let i = 0; i < newTabSocialLinks.length; i++) {
  49 |     const social = newTabSocialLinks[i];
  50 |     const tcNumber = 27 + i;
  51 |     test(`TC-${tcNumber}: Should open ${social.name} link in a new tab @smoke`, async ({ page, context }) => {
  52 |       const footer = new FooterLinks(page);
  53 |       const [newPage] = await Promise.all([
  54 |         context.waitForEvent('page'),
  55 |         social.click(footer),
  56 |       ]);
  57 |       expect(newPage).toBeDefined();
  58 |       await newPage.close();
  59 |     });
  60 |   }
  61 | 
  62 |   // TikTok opens in the SAME TAB – TC-34
  63 |   test('TC-34: Should navigate to TikTok page in the same tab @smoke', async ({ page }) => {
  64 |     const footer = new FooterLinks(page);
  65 |     await footer.clickTiktok();
  66 |     // URL assertion already inside clickTiktok method (expect(page).toHaveURL(/tiktok\.com/))
  67 |   });
  68 | });
```