# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/eventCheckout.spec.ts >> Event Checkout Flows @regression >> TC-09: Ticket quantity increase @smoke
- Location: tests/specs/ui/eventCheckout.spec.ts:37:3

# Error details

```
Test timeout of 60000ms exceeded.
```

```
Error: locator.click: Test timeout of 60000ms exceeded.
Call log:
  - waiting for getByRole('link', { name: 'Events', exact: true })

```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - main [ref=e2]:
    - generic [ref=e3]:
      - generic [ref=e4]:
        - navigation [ref=e6]:
          - generic [ref=e7]:
            - link "funz FunZ" [ref=e8] [cursor=pointer]:
              - /url: ""
              - img "funz" [ref=e9]
              - generic [ref=e10]: FunZ
            - button "Open menu" [ref=e11] [cursor=pointer]
        - generic [ref=e12]:
          - generic [ref=e13]:
            - generic [ref=e14]:
              - heading "Your Money." [level=1] [ref=e15]
              - heading "Your Lifestyle." [level=1] [ref=e16]
              - heading "One App." [level=1] [ref=e17]
            - paragraph [ref=e18]: Manage your finances, discover events, make payments, save smarter, and grow your business, all from one powerful platform.
            - generic [ref=e19]:
              - link "app store Download on the App Store" [ref=e20] [cursor=pointer]:
                - /url: https://apps.apple.com/ng/app/funz/id6738841489
                - img "app store" [ref=e21]
                - paragraph [ref=e22]:
                  - generic [ref=e23]: Download on the
                  - generic [ref=e24]: App Store
              - link "play store GET IT ON Google Play" [ref=e25] [cursor=pointer]:
                - /url: https://play.google.com/store/apps/details?id=com.funzmobile.app&pcampaignid=web_share
                - img "play store" [ref=e26]
                - paragraph [ref=e27]:
                  - generic [ref=e28]: GET IT ON
                  - generic [ref=e29]: Google Play
          - generic [ref=e32]:
            - img "QR Code" [ref=e34]
            - paragraph [ref=e35]: Scan to Download
          - generic:
            - img "receive money" [ref=e36]
            - img "send money" [ref=e37]
      - generic [ref=e40]:
        - generic [ref=e41]:
          - paragraph [ref=e42]: "0.0"
          - paragraph [ref=e43]: RATING ON APP STORE
        - generic [ref=e44]:
          - paragraph [ref=e45]: ₦0+
          - paragraph [ref=e46]: TRANSACTIONS PROCESSED ON FUNZ
        - generic [ref=e47]:
          - paragraph [ref=e48]: 0k+
          - paragraph [ref=e49]: USERS
      - generic [ref=e51]:
        - generic [ref=e52]:
          - generic [ref=e53]:
            - heading "Everything You Need," [level=2] [ref=e54]
            - heading "All in One Place" [level=2] [ref=e55]
          - paragraph [ref=e56]: FunZ brings together financial tools, event experiences, and business solutions designed to make everyday life simpler.
        - generic [ref=e58]:
          - generic [ref=e59]:
            - generic: Send & Receive Payments
            - generic:
              - generic:
                - heading "Send & Receive Payments" [level=3]
                - paragraph: Move money instantly and securely between friends, family, and businesses anytime you need it.
              - generic:
                - img "Send and receive money on phone"
          - generic [ref=e60]:
            - generic: Bill Payments
            - generic:
              - generic:
                - heading "Bill Payments" [level=3]
                - paragraph: Pay electricity, internet, TV, and other essential bills in just a few taps without stress or delays.
              - generic:
                - img "Person paying bills on phone"
          - generic [ref=e61]:
            - generic: Events
            - generic:
              - generic:
                - heading "Events" [level=3]
                - paragraph: Discover, explore, and buy tickets to exciting events around you all in one seamless experience.
              - generic:
                - img "Concert event crowd"
          - generic [ref=e62]:
            - generic: QR Code Payments
            - generic:
              - generic:
                - heading "QR Code Payments" [level=3]
                - paragraph: Scan, pay, or get paid instantly by simply scanning a QR code. Fast, contactless, and secure.
              - generic:
                - img "QR code payment scan"
          - generic [ref=e63]:
            - generic: Card Payments
            - generic:
              - generic:
                - heading "Card Payments" [level=3]
                - paragraph: Spend your way online and in-store with a secure physical and virtual FunZ card, designed for safe and flexible transactions.
              - generic:
                - img "Card payment terminal"
          - generic [ref=e64]:
            - generic: Business Accounts
            - generic:
              - generic:
                - heading "Business Accounts" [level=3]
                - paragraph: Run your business with ease, accept payments, manage transactions, and stay organized from a single dashboard.
              - generic:
                - img "Business dashboard on laptop"
          - generic [ref=e65]:
            - generic: Suites and Hospitality
            - generic:
              - generic:
                - heading "Suites and Hospitality" [level=3]
                - paragraph: With FunZ, hospitality is made easy. Buy and sell restaurant meals, explore menus, and book hotels, all in one place.
              - generic:
                - img "Waiter holding a covered serving tray"
          - generic [ref=e66]:
            - generic: POS
            - generic:
              - generic:
                - heading "POS" [level=3]
                - paragraph: FunZ provides POS terminals for seamless payments and NFC-enabled cards for students, making everyday transactions quick, easy, and convenient.
              - generic:
                - img "Hand holding a FunZ POS payment terminal"
      - generic [ref=e69]:
        - generic [ref=e70]:
          - img "petal" [ref=e72]
          - img "funz profile screen" [ref=e74]
        - generic [ref=e75]:
          - generic [ref=e76]:
            - img "Joyce smiling" [ref=e77]
            - img "ball" [ref=e78]
          - generic [ref=e79]:
            - generic [ref=e80]:
              - heading "Built for Simplicity." [level=2] [ref=e81]
              - heading "Designed for Growth." [level=2] [ref=e82]
            - paragraph [ref=e83]: FunZ gives you the tools to stay in control.
            - list [ref=e84]:
              - listitem [ref=e85]:
                - generic [ref=e86]: ✓
                - generic [ref=e87]: Real-time transaction tracking
              - listitem [ref=e88]:
                - generic [ref=e89]: ✓
                - generic [ref=e90]: Secure payments and transfers
              - listitem [ref=e91]:
                - generic [ref=e92]: ✓
                - generic [ref=e93]: Easy event ticket purchases
              - listitem [ref=e94]:
                - generic [ref=e95]: ✓
                - generic [ref=e96]: Smart spending insights
              - listitem [ref=e97]:
                - generic [ref=e98]: ✓
                - generic [ref=e99]: Business-friendly payment solutions
              - listitem [ref=e100]:
                - generic [ref=e101]: ✓
                - generic [ref=e102]: Seamless user experience
        - img "flower" [ref=e104]
      - generic [ref=e105]:
        - generic [ref=e106]:
          - heading "Fund Your FunZ Account" [level=2] [ref=e107]
          - img "Fund Your FunZ Account" [ref=e109]
        - generic [ref=e110]:
          - generic [ref=e111]:
            - button "1" [ref=e112] [cursor=pointer]
            - button "2" [ref=e113] [cursor=pointer]
            - button "3" [ref=e114] [cursor=pointer]
            - button "4" [ref=e117] [cursor=pointer]
          - generic [ref=e118]:
            - button [ref=e119] [cursor=pointer]
            - button [ref=e122] [cursor=pointer]
      - generic [ref=e126]:
        - generic [ref=e127]:
          - img "Mockup" [ref=e128]
          - img "Mockup" [ref=e129]
          - img "Mockup" [ref=e130]
          - img "Mockup" [ref=e131]
          - img "Mockup" [ref=e132]
          - img "Mockup" [ref=e133]
          - img "Mockup" [ref=e134]
          - img "Mockup" [ref=e135]
          - img "Mockup" [ref=e136]
        - generic [ref=e137]:
          - img "Mockup" [ref=e138]
          - img "Mockup" [ref=e139]
          - img "Mockup" [ref=e140]
          - img "Mockup" [ref=e141]
          - img "Mockup" [ref=e142]
          - img "Mockup" [ref=e143]
          - img "Mockup" [ref=e144]
          - img "Mockup" [ref=e145]
          - img "Mockup" [ref=e146]
        - generic [ref=e147]:
          - img "Mockup" [ref=e148]
          - img "Mockup" [ref=e149]
          - img "Mockup" [ref=e150]
          - img "Mockup" [ref=e151]
          - img "Mockup" [ref=e152]
          - img "Mockup" [ref=e153]
          - img "Mockup" [ref=e154]
          - img "Mockup" [ref=e155]
          - img "Mockup" [ref=e156]
        - generic [ref=e157]:
          - img "Mockup" [ref=e158]
          - img "Mockup" [ref=e159]
          - img "Mockup" [ref=e160]
          - img "Mockup" [ref=e161]
          - img "Mockup" [ref=e162]
          - img "Mockup" [ref=e163]
          - img "Mockup" [ref=e164]
          - img "Mockup" [ref=e165]
          - img "Mockup" [ref=e166]
      - generic [ref=e167]:
        - generic [ref=e168]:
          - heading "Trusted by Thousands of Users" [level=2] [ref=e169]
          - paragraph [ref=e170]: Join a growing community of individuals and businesses using FunZ to simplify payments, manage finances, and access exciting experiences.
          - generic [ref=e171]:
            - generic [ref=e172]:
              - paragraph [ref=e174]: "4.2"
              - paragraph [ref=e177]: on Google Play
              - img "hand-drawn line" [ref=e178]
            - generic [ref=e179]:
              - paragraph [ref=e181]: "4.6"
              - paragraph [ref=e184]: on App Store
              - img "hand-drawn line" [ref=e185]
        - generic [ref=e186]:
          - region "User reviews" [ref=e187]:
            - generic [ref=e189]:
              - group [ref=e190]:
                - figure [ref=e191]:
                  - paragraph [ref=e192]: Ubulu H.
                  - blockquote [ref=e193]: One of the best Fintech app I have come across, very smooth and good user experience, no lagging buggy interface, wish more people will discover how amazing this app is
              - group [ref=e205]:
                - figure [ref=e206]:
                  - paragraph [ref=e207]: Bwankwot B.
                  - blockquote [ref=e208]: FunZ platform is coming in new and well organized. There are similar platforms but FunZ is quite exceptional, started strong, with good seamless network and other opportunities to make and save money. Great app.
              - group [ref=e220]:
                - figure [ref=e221]:
                  - paragraph [ref=e222]: Cyril A.
                  - blockquote [ref=e223]: This Funz App is really so smooth, instant and easy to navigate. It's a new App, and has more features you wouldn't get on similar Apps. Give it a try and see that it's an all in one App.
              - group [ref=e235]:
                - figure [ref=e236]:
                  - paragraph [ref=e237]: Jack NG.
                  - blockquote [ref=e238]: I won't even lie! buying tickets for events on this app is the coolest thing ever! being able to do entertainment and Fintech on the same app? that's beautiful ❤️ I love the app
              - group [ref=e250]:
                - figure [ref=e251]:
                  - paragraph [ref=e252]: Tukur M.
                  - blockquote [ref=e253]: I love the UI of the FunZ app, it's clean, beautiful, and very appealing to the eyes. Great user experience! I truly enjoy using it
              - group [ref=e265]:
                - figure [ref=e266]:
                  - paragraph [ref=e267]: Williams S.
                  - blockquote [ref=e268]: Seamless money transaction, enables events tickets purchase, savings and a lot more. What an incredible experience.
              - group [ref=e280]:
                - figure [ref=e281]:
                  - paragraph [ref=e282]: Faith O.
                  - blockquote [ref=e283]: The look and feel of the app is pleasing to the eye. I love it!
              - group [ref=e295]:
                - figure [ref=e296]:
                  - paragraph [ref=e297]: Favour C.
                  - blockquote [ref=e298]: Funz app is the best. Banking made easy.
          - group "Testimonial slides" [ref=e312]:
            - button "Show testimonial 1 of 8" [ref=e315] [cursor=pointer]: "01"
            - button "Show testimonial 2 of 8" [ref=e318] [cursor=pointer]: "02"
            - button "Show testimonial 3 of 8" [ref=e321] [cursor=pointer]: "03"
            - button "Show testimonial 4 of 8" [ref=e324] [cursor=pointer]: "04"
            - button "Show testimonial 5 of 8" [ref=e327] [cursor=pointer]: "05"
            - button "Show testimonial 6 of 8" [ref=e330] [cursor=pointer]: "06"
            - button "Show testimonial 7 of 8" [ref=e333] [cursor=pointer]: "07"
            - button "Show testimonial 8 of 8" [ref=e336] [cursor=pointer]: "08"
      - generic [ref=e340]:
        - generic [ref=e341]:
          - heading "Insights, Tips & Opportunities" [level=2] [ref=e342]
          - paragraph [ref=e343]: Stay informed with practical financial advice, product updates, event highlights, and stories designed to help you make the most of your FunZ experience.
        - region "Latest blog posts" [ref=e344]:
          - button "Previous blog posts" [disabled] [ref=e345]
          - button "Next blog posts" [ref=e348] [cursor=pointer]
          - generic [ref=e352]:
            - group [ref=e353]:
              - article [ref=e354]:
                - img "What’s New and Why You Should Update Your FunZ App Today" [ref=e356]
                - generic [ref=e357]:
                  - generic [ref=e358]: Product Updates
                  - paragraph [ref=e359]: 2 minutes read
                  - link "What’s New and Why You Should Update Your FunZ App Today" [ref=e360] [cursor=pointer]:
                    - /url: blog/whats-new-and-why-you-should-update-your-funz-app-today
                  - paragraph [ref=e361]: We’re excited to share that the latest FunZ app build is officially live on both the Play Store and App Store! This isn’t just a regular bug-fix update. We’ve m
                  - link "Read More" [ref=e362] [cursor=pointer]:
                    - /url: blog/whats-new-and-why-you-should-update-your-funz-app-today
            - group [ref=e363]:
              - article [ref=e364]:
                - 'img "Building a Brand That Clicks: Inside the Mind of FunZ’s Marketing Manager" [ref=e366]'
                - generic [ref=e367]:
                  - generic [ref=e368]: Stories
                  - paragraph [ref=e369]: 6 minutes read
                  - 'link "Building a Brand That Clicks: Inside the Mind of FunZ’s Marketing Manager" [ref=e370] [cursor=pointer]':
                    - /url: blog/building-a-brand-that-clicks-inside-the-mind-of-funzs-marketing-manager
                  - paragraph [ref=e371]: Before she was running campaigns and making people scan QR codes for fun and ease, Joyce Ogbajiogu was buried in law books, trying to figure out what life reall
                  - link "Read More" [ref=e372] [cursor=pointer]:
                    - /url: blog/building-a-brand-that-clicks-inside-the-mind-of-funzs-marketing-manager
            - group [ref=e373]:
              - article [ref=e374]:
                - img "How FunZ Is Redefining QR Code Payments in Nigeria" [ref=e376]
                - generic [ref=e377]:
                  - generic [ref=e378]: Product Updates
                  - paragraph [ref=e379]: 4 minutes read
                  - link "How FunZ Is Redefining QR Code Payments in Nigeria" [ref=e380] [cursor=pointer]:
                    - /url: blog/how-funz-is-redefining-qr-code-payments-in-nigeria
                  - paragraph [ref=e381]: In the middle of a suya queue. At a tech event on campus. In the hands of a puff-puff vendor at your favourite corner shop. Something powerful is quietly shifti
                  - link "Read More" [ref=e382] [cursor=pointer]:
                    - /url: blog/how-funz-is-redefining-qr-code-payments-in-nigeria
            - group [ref=e383]:
              - article [ref=e384]:
                - img "We Weren’t Poor. We Just Couldn’t Afford To Misbehave Financially.— Adeife, 25" [ref=e386]
                - generic [ref=e387]:
                  - generic [ref=e388]: Stories
                  - paragraph [ref=e389]: 5 minutes read
                  - link "We Weren’t Poor. We Just Couldn’t Afford To Misbehave Financially.— Adeife, 25" [ref=e390] [cursor=pointer]:
                    - /url: blog/we-werent-poor-we-just-couldnt-afford-to-misbehave-financially-adeife-25
                  - paragraph [ref=e391]: When you’re scrolling on X and you see takes like, “You don’t owe your parents anything, you didn’t ask to be born” it’s easy to double-tap and move on. B
                  - link "Read More" [ref=e392] [cursor=pointer]:
                    - /url: blog/we-werent-poor-we-just-couldnt-afford-to-misbehave-financially-adeife-25
            - group [ref=e393]:
              - article [ref=e394]:
                - img "Why Nigerians Don’t Save—and How FunZ Helps" [ref=e396]
                - generic [ref=e397]:
                  - generic [ref=e398]: Events
                  - paragraph [ref=e399]: 3 minutes read
                  - link "Why Nigerians Don’t Save—and How FunZ Helps" [ref=e400] [cursor=pointer]:
                    - /url: blog/why-nigerians-dont-save-and-how-funz-helps
                  - paragraph [ref=e401]: Saving money in Nigeria right now? It’s starting to feel like a myth. Food is expensive. Transportation fees are crazy. You blink and there’s one new urgent bil
                  - link "Read More" [ref=e402] [cursor=pointer]:
                    - /url: blog/why-nigerians-dont-save-and-how-funz-helps
            - group [ref=e403]:
              - article [ref=e404]:
                - img "Florence Doesn’t Have a Job, But She Has the Best Lagos Party Life I’ve Seen" [ref=e406]
                - generic [ref=e407]:
                  - generic [ref=e408]: Bank & Boujee
                  - paragraph [ref=e409]: 5 minutes read
                  - link "Florence Doesn’t Have a Job, But She Has the Best Lagos Party Life I’ve Seen" [ref=e410] [cursor=pointer]:
                    - /url: blog/florence-doesnt-have-a-job-but-she-has-the-best-lagos-party-life-ive-seen
                  - paragraph [ref=e411]: I was working that night. Shots N’ Bikinis — an overnight party at Vogue Beach, Oniru. It was Sunday, April 20th, 2024. Flaming shots, dance circles, guys,
                  - link "Read More" [ref=e412] [cursor=pointer]:
                    - /url: blog/florence-doesnt-have-a-job-but-she-has-the-best-lagos-party-life-ive-seen
      - generic [ref=e416]:
        - generic [ref=e417]:
          - heading "FAQs" [level=2] [ref=e418]
          - list [ref=e419]:
            - listitem [ref=e420]:
              - button "How do I create an account on FunZ?" [expanded] [ref=e421] [cursor=pointer]
            - listitem [ref=e428]:
              - button "Do I need to complete verification (KYC)?" [ref=e429] [cursor=pointer]
            - listitem [ref=e432]:
              - button "Are there any fees for using FunZ?" [ref=e433] [cursor=pointer]
            - listitem [ref=e436]:
              - button "How fast are transfers on FunZ?" [ref=e437] [cursor=pointer]
            - listitem [ref=e440]:
              - button "Can I send money to other bank accounts?" [ref=e441] [cursor=pointer]
            - listitem [ref=e444]:
              - button "How secure is my FunZ account?" [ref=e445] [cursor=pointer]
            - listitem [ref=e448]:
              - button "How do events work on FunZ?" [ref=e449] [cursor=pointer]
            - listitem [ref=e452]:
              - button "Can I transfer or resend event tickets?" [ref=e453] [cursor=pointer]
            - listitem [ref=e456]:
              - button "What happens if an event is cancelled?" [ref=e457] [cursor=pointer]
            - listitem [ref=e460]:
              - button "How do I contact FunZ support?" [ref=e461] [cursor=pointer]
        - generic [ref=e464]:
          - heading "Answers" [level=2] [ref=e465]
          - generic [ref=e466]:
            - img "mosaic" [ref=e467]
            - generic [ref=e468]:
              - heading "How do I create an account on FunZ?" [level=3] [ref=e475]
              - paragraph [ref=e477]: Download the app and sign up in minutes. You'll complete a quick verification process to secure your account.
      - generic [ref=e479]:
        - heading "Strongly backed by our partners" [level=2] [ref=e480]
        - generic [ref=e481]:
          - img "9PSB logo" [ref=e483]
          - img "Xpress Wallet logo" [ref=e485]
          - img "Providus Bank logo" [ref=e487]
          - img "Monnify logo" [ref=e489]
          - img "Fintava logo" [ref=e491]
          - img "Fidelity Bank logo" [ref=e493]
      - generic [ref=e494]:
        - generic [ref=e495]:
          - heading "In every moment, a spark of fun. On every screen, a world to win." [level=2] [ref=e496]
          - paragraph [ref=e497]: Take control of your finances, discover exciting events, and access powerful tools designed for everyday life.
        - generic [ref=e498]:
          - link [ref=e499] [cursor=pointer]:
            - /url: https://apps.apple.com/ng/app/funz/id6738841489
            - img "app store" [ref=e500]
            - generic [ref=e501]:
              - paragraph [ref=e502]: Download on the
              - paragraph [ref=e503]: App Store
          - link [ref=e504] [cursor=pointer]:
            - /url: https://play.google.com/store/apps/details?id=com.funzmobile.app&pcampaignid=web_share
            - img "app store" [ref=e505]
            - generic [ref=e506]:
              - paragraph [ref=e507]: Download on the
              - paragraph [ref=e508]: Google Play
        - generic [ref=e509]:
          - img "QR Code" [ref=e511]
          - paragraph [ref=e512]: Scan to Download
  - contentinfo [ref=e513]:
    - generic [ref=e514]:
      - generic [ref=e515]:
        - heading "Stay Ahead with FunZ" [level=2] [ref=e516]
        - paragraph [ref=e517]: Get product updates, financial tips, event announcements, and exclusive opportunities delivered directly to your inbox.
      - generic [ref=e518]:
        - textbox "Email address" [ref=e520]:
          - /placeholder: Enter your email address
        - button "Subscribe to mailing list" [ref=e522] [cursor=pointer]:
          - img "abstract icon"
        - generic [ref=e523]:
          - paragraph [ref=e524]: COMPANY
          - list [ref=e525]:
            - listitem [ref=e526]:
              - link "About Us" [ref=e528] [cursor=pointer]:
                - /url: our-story
            - listitem [ref=e529]:
              - link "Reach Out to Us" [ref=e531] [cursor=pointer]:
                - /url: contact-us
            - listitem [ref=e532]:
              - link "Privacy Policy" [ref=e534] [cursor=pointer]:
                - /url: privacy-policy
            - listitem [ref=e535]:
              - link "Terms & Conditions" [ref=e537] [cursor=pointer]:
                - /url: terms-and-conditions
            - listitem [ref=e538]:
              - link "Agent Terms" [ref=e540] [cursor=pointer]:
                - /url: agent-terms
        - generic [ref=e541]:
          - paragraph [ref=e542]: PRODUCTS
          - list [ref=e543]:
            - listitem [ref=e544]:
              - link "Send and Receive" [ref=e546] [cursor=pointer]:
                - /url: send-and-receive
            - listitem [ref=e547]:
              - link "Pay Bills" [ref=e549] [cursor=pointer]:
                - /url: pay-bills
            - listitem [ref=e550]:
              - link "Payment Gateway" [ref=e552] [cursor=pointer]:
                - /url: https://payment.funzweb.com/
            - listitem [ref=e553]:
              - link "FunZ Suites" [ref=e555] [cursor=pointer]:
                - /url: https://www.funzsuites.com/
            - listitem [ref=e556]:
              - link "FunZ Edu" [ref=e558] [cursor=pointer]:
                - /url: https://www.funzedupay.com/
            - listitem [ref=e559]:
              - generic [ref=e560]:
                - generic [ref=e561]: FunZ Cards
                - generic [ref=e562]: Coming Soon
        - generic [ref=e563]:
          - paragraph [ref=e564]: RESOURCES
          - list [ref=e565]:
            - listitem [ref=e566]:
              - link "Blog" [ref=e568] [cursor=pointer]:
                - /url: blog?filter=view-all
            - listitem [ref=e569]:
              - link "Careers" [ref=e571] [cursor=pointer]:
                - /url: jobs
            - listitem [ref=e572]:
              - link "FAQs" [ref=e574] [cursor=pointer]:
                - /url: faq
        - generic [ref=e575]:
          - paragraph [ref=e576]: COMMUNITY
          - list [ref=e577]:
            - listitem [ref=e578]:
              - link "Referral" [ref=e580] [cursor=pointer]:
                - /url: invite
            - listitem [ref=e581]:
              - link "Whatsapp Community" [ref=e583] [cursor=pointer]:
                - /url: https://wa.me/+2349160143868
        - link "abstract icon Facebook" [ref=e585] [cursor=pointer]:
          - /url: https://www.facebook.com/profile.php?id=61559510318630
          - img "abstract icon"
          - generic [ref=e586]: Facebook
        - link "abstract icon Instagram" [ref=e588] [cursor=pointer]:
          - /url: https://www.instagram.com/funz.ng?igsh=NGJ2cGJwNWRmMHZ4
          - img "abstract icon"
          - generic [ref=e589]: Instagram
        - link "abstract icon Tiktok" [ref=e591] [cursor=pointer]:
          - /url: https://www.tiktok.com/@funz_ng?_t=8nWbV11YNAU&_r=1
          - img "abstract icon"
          - generic [ref=e592]: Tiktok
        - link "abstract icon Twitter (X)" [ref=e594] [cursor=pointer]:
          - /url: https://twitter.com/FunZ_ng
          - img "abstract icon"
          - generic [ref=e595]: Twitter (X)
        - link "abstract icon Linkedin" [ref=e597] [cursor=pointer]:
          - /url: https://www.linkedin.com/company/funz-finance/
          - img "abstract icon"
          - generic [ref=e598]: Linkedin
        - link "abstract icon Spotify" [ref=e600] [cursor=pointer]:
          - /url: https://creators.spotify.com/pod/show/funz-ng
          - img "abstract icon"
          - generic [ref=e601]: Spotify
        - link "abstract icon Youtube" [ref=e603] [cursor=pointer]:
          - /url: http://www.youtube.com/@FunZ_NG
          - img "abstract icon"
          - generic [ref=e604]: Youtube
        - link "abstract icon Snapchat" [ref=e606] [cursor=pointer]:
          - /url: https://www.snapchat.com/add/funz_ng?share_id=tVORRA12P1M&locale=en-GB
          - img "abstract icon"
          - generic [ref=e607]: Snapchat
        - link "abstract icon info@funzweb.com" [ref=e610] [cursor=pointer]:
          - /url: mailto:info@funzweb.com
          - img "abstract icon"
          - generic [ref=e611]: info@funzweb.com
        - link "abstract icon 0916 014 3868" [ref=e613] [cursor=pointer]:
          - /url: https://wa.me/+2349160143868
          - img "abstract icon"
          - generic [ref=e614]: 0916 014 3868
      - generic [ref=e616]:
        - link [ref=e617] [cursor=pointer]:
          - /url: ""
          - img "FunZ" [ref=e618]
        - generic [ref=e619]:
          - paragraph: FunZ
          - paragraph [ref=e620]: FunZ is an innovative platform, offering financial services to individuals and businesses. The platform also bridges the gap between event organizers and their potential attendees, enhancing and creating a seamless experience for individuals who aim to explore and create long-lasting memories.
          - paragraph [ref=e621]: Copyright © 2027 FunZ
          - paragraph [ref=e622]: 148/150, Bode Thomas street, Surulere, Lagos | No 6 New Site Road Oji Urban Market, Oji River, Enugu, Nigeria
  - alert [ref=e623]
```

# Test source

```ts
  1  | import { Page, Locator, expect } from '@playwright/test';
  2  | 
  3  | export class EventPage {
  4  |   readonly page: Page;
  5  |   readonly eventsLink: Locator;
  6  |   readonly eventItem: Locator;
  7  |   readonly increaseQtyButton: Locator;
  8  |   readonly getTicketsButton: Locator;
  9  |   readonly addToCartButton: Locator;
  10 |   readonly quantityError: Locator;
  11 | 
  12 |   constructor(page: Page) {
  13 |     this.page = page;
  14 |     this.eventsLink = page.getByRole('link', { name: 'Events', exact: true });
  15 |     this.eventItem = page.getByRole('link', { name: 'Access Pass Event Access Pass' }).first();
  16 |     this.increaseQtyButton = page.getByRole('button', { name: 'increase qty' }).nth(1);
  17 |     this.getTicketsButton = page.getByRole('button', { name: 'Get Tickets' });
  18 |     this.addToCartButton = page.getByRole('button', { name: 'Add to cart' });
  19 |     this.quantityError = page.locator('div').filter({ hasText: 'Please select your ticket' });
  20 |   }
  21 | 
  22 |   async gotoEvents() {
> 23 |     await this.eventsLink.click();
     |                           ^ Error: locator.click: Test timeout of 60000ms exceeded.
  24 |   }
  25 | 
  26 |   async handleCountryMismatch() {
  27 |     await this.page.waitForLoadState('domcontentloaded');
  28 |   
  29 |     // Get current selected country from combobox text
  30 |     const combobox = this.page.getByRole('combobox', { name: 'select event location' });
  31 |     const currentCountry = await combobox.textContent();
  32 |     if (currentCountry?.includes('Nigeria')) return; // Already correct
  33 |   
  34 |     // Open combobox and wait for options
  35 |     await combobox.click();
  36 |     const nigeriaOption = this.page.getByRole('option', { name: 'Nigeria' });
  37 |     await nigeriaOption.waitFor({ state: 'visible' });
  38 |     await nigeriaOption.click();
  39 |   
  40 |     // Verify URL and content changed to Nigeria
  41 |     await expect(this.page).toHaveURL(/country=NG|nigeria/i);
  42 |     await expect(this.page.getByText(/No upcoming Events/i)).not.toBeVisible();
  43 |   }
  44 | 
  45 |   async selectEvent() {
  46 |     await this.handleCountryMismatch();
  47 | 
  48 |     // Ensure event link is visible before interaction
  49 |     await this.eventItem.waitFor({ state: 'visible' });
  50 | 
  51 |     await Promise.all([
  52 |       this.page.waitForURL(/\/events\/[\w-]+/, { timeout: 30000 }),
  53 |       this.eventItem.click(),
  54 |     ]);
  55 |   }
  56 | 
  57 |   async increaseTicketQuantity() {
  58 |     await this.increaseQtyButton.click();
  59 |     // Verify quantity increased (assume aria-label or text shows new value)
  60 |     await expect(this.increaseQtyButton).toBeVisible();
  61 |   }
  62 | 
  63 |   async clickGetTickets() {
  64 |     await this.getTicketsButton.click();
  65 |   }
  66 | 
  67 |   async clickAddToCart() {
  68 |   await this.addToCartButton.click();
  69 |   }
  70 |   
  71 |   async assertQuantityErrorVisible() {
  72 |     await expect(this.quantityError.first()).toBeVisible();
  73 |   }
  74 | }
```