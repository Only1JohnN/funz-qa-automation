# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/footerLinks.spec.ts >> Footer Links Verification @regression >> TC-25: Should navigate to Terms and Conditions page with correct URL @smoke
- Location: tests/specs/ui/footerLinks.spec.ts:30:5

# Error details

```
Test timeout of 60000ms exceeded.
```

```
Error: locator.click: Test timeout of 60000ms exceeded.
Call log:
  - waiting for getByRole('link', { name: 'Terms and Conditions' })

```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - main [ref=e2]:
    - generic [ref=e3]:
      - generic [ref=e4]:
        - navigation [ref=e5]:
          - generic [ref=e6]:
            - link "funz FunZ" [ref=e7] [cursor=pointer]:
              - /url: /
              - img "funz" [ref=e8]
              - generic [ref=e9]: FunZ
            - button "Open menu" [ref=e10] [cursor=pointer]
        - generic [ref=e11]:
          - generic [ref=e12]:
            - generic [ref=e13]:
              - heading "Your Money." [level=1] [ref=e14]
              - heading "Your Lifestyle." [level=1] [ref=e15]
              - heading "One App." [level=1] [ref=e16]
            - paragraph [ref=e17]: Manage your finances, discover events, make payments, save smarter, and grow your business, all from one powerful platform.
            - generic [ref=e18]:
              - link "app store Download on the App Store" [ref=e19] [cursor=pointer]:
                - /url: https://apps.apple.com/ng/app/funz/id6738841489
                - img "app store" [ref=e20]
                - paragraph [ref=e21]:
                  - generic [ref=e22]: Download on the
                  - generic [ref=e23]: App Store
              - link "play store GET IT ON Google Play" [ref=e24] [cursor=pointer]:
                - /url: https://play.google.com/store/apps/details?id=com.funzmobile.app&pcampaignid=web_share
                - img "play store" [ref=e25]
                - paragraph [ref=e26]:
                  - generic [ref=e27]: GET IT ON
                  - generic [ref=e28]: Google Play
          - generic [ref=e31]:
            - img "QR Code" [ref=e33]
            - paragraph [ref=e34]: Scan to Download
          - generic:
            - img "receive money" [ref=e35]
            - img "send money" [ref=e36]
      - generic [ref=e39]:
        - generic [ref=e40]:
          - paragraph [ref=e41]: "0.0"
          - paragraph [ref=e42]: RATING ON APP STORE
        - generic [ref=e43]:
          - paragraph [ref=e44]: ₦0+
          - paragraph [ref=e45]: TRANSACTIONS PROCESSED ON FUNZ
        - generic [ref=e46]:
          - paragraph [ref=e47]: 0k+
          - paragraph [ref=e48]: USERS
      - generic [ref=e50]:
        - generic [ref=e51]:
          - generic [ref=e52]:
            - heading "Everything You Need," [level=2] [ref=e53]
            - heading "All in One Place" [level=2] [ref=e54]
          - paragraph [ref=e55]: FunZ brings together financial tools, event experiences, and business solutions designed to make everyday life simpler.
        - generic [ref=e57]:
          - generic [ref=e58]:
            - generic: Send & Receive Payments
            - generic:
              - generic:
                - heading "Send & Receive Payments" [level=3]
                - paragraph: Move money instantly and securely between friends, family, and businesses anytime you need it.
              - generic:
                - img "Send and receive money on phone"
          - generic [ref=e59]:
            - generic: Bill Payments
            - generic:
              - generic:
                - heading "Bill Payments" [level=3]
                - paragraph: Pay electricity, internet, TV, and other essential bills in just a few taps without stress or delays.
              - generic:
                - img "Person paying bills on phone"
          - generic [ref=e60]:
            - generic: Events
            - generic:
              - generic:
                - heading "Events" [level=3]
                - paragraph: Discover, explore, and buy tickets to exciting events around you all in one seamless experience.
              - generic:
                - img "Concert event crowd"
          - generic [ref=e61]:
            - generic: QR Code Payments
            - generic:
              - generic:
                - heading "QR Code Payments" [level=3]
                - paragraph: Scan, pay, or get paid instantly by simply scanning a QR code. Fast, contactless, and secure.
              - generic:
                - img "QR code payment scan"
          - generic [ref=e62]:
            - generic: Card Payments
            - generic:
              - generic:
                - heading "Card Payments" [level=3]
                - paragraph: Spend your way online and in-store with a secure physical and virtual FunZ card, designed for safe and flexible transactions.
              - generic:
                - img "Card payment terminal"
          - generic [ref=e63]:
            - generic: Business Accounts
            - generic:
              - generic:
                - heading "Business Accounts" [level=3]
                - paragraph: Run your business with ease, accept payments, manage transactions, and stay organized from a single dashboard.
              - generic:
                - img "Business dashboard on laptop"
          - generic [ref=e64]:
            - generic: Suites and Hospitality
            - generic:
              - generic:
                - heading "Suites and Hospitality" [level=3]
                - paragraph: With FunZ, hospitality is made easy. Buy and sell restaurant meals, explore menus, and book hotels, all in one place.
              - generic:
                - img "Waiter holding a covered serving tray"
          - generic [ref=e65]:
            - generic: POS
            - generic:
              - generic:
                - heading "POS" [level=3]
                - paragraph: FunZ provides POS terminals for seamless payments and NFC-enabled cards for students, making everyday transactions quick, easy, and convenient.
              - generic:
                - img "Hand holding a FunZ POS payment terminal"
      - generic [ref=e68]:
        - generic [ref=e69]:
          - img "petal" [ref=e71]
          - img "funz profile screen" [ref=e73]
        - generic [ref=e74]:
          - generic [ref=e75]:
            - img "Joyce smiling" [ref=e76]
            - img "ball" [ref=e77]
          - generic [ref=e78]:
            - generic [ref=e79]:
              - heading "Built for Simplicity." [level=2] [ref=e80]
              - heading "Designed for Growth." [level=2] [ref=e81]
            - paragraph [ref=e82]: FunZ gives you the tools to stay in control.
            - list [ref=e83]:
              - listitem [ref=e84]:
                - generic [ref=e85]: ✓
                - generic [ref=e86]: Real-time transaction tracking
              - listitem [ref=e87]:
                - generic [ref=e88]: ✓
                - generic [ref=e89]: Secure payments and transfers
              - listitem [ref=e90]:
                - generic [ref=e91]: ✓
                - generic [ref=e92]: Easy event ticket purchases
              - listitem [ref=e93]:
                - generic [ref=e94]: ✓
                - generic [ref=e95]: Smart spending insights
              - listitem [ref=e96]:
                - generic [ref=e97]: ✓
                - generic [ref=e98]: Business-friendly payment solutions
              - listitem [ref=e99]:
                - generic [ref=e100]: ✓
                - generic [ref=e101]: Seamless user experience
        - img "flower" [ref=e103]
      - generic [ref=e104]:
        - generic [ref=e105]:
          - heading "Fund Your FunZ Account" [level=2] [ref=e106]
          - img "Fund Your FunZ Account" [ref=e108]
        - generic [ref=e109]:
          - generic [ref=e110]:
            - button "1" [ref=e111] [cursor=pointer]
            - button "2" [ref=e112] [cursor=pointer]
            - button "3" [ref=e113] [cursor=pointer]
            - button "4" [ref=e116] [cursor=pointer]
          - generic [ref=e117]:
            - button [ref=e118] [cursor=pointer]
            - button [ref=e121] [cursor=pointer]
      - generic [ref=e125]:
        - generic [ref=e126]:
          - img "Mockup" [ref=e127]
          - img "Mockup" [ref=e128]
          - img "Mockup" [ref=e129]
          - img "Mockup" [ref=e130]
          - img "Mockup" [ref=e131]
          - img "Mockup" [ref=e132]
          - img "Mockup" [ref=e133]
          - img "Mockup" [ref=e134]
          - img "Mockup" [ref=e135]
        - generic [ref=e136]:
          - img "Mockup" [ref=e137]
          - img "Mockup" [ref=e138]
          - img "Mockup" [ref=e139]
          - img "Mockup" [ref=e140]
          - img "Mockup" [ref=e141]
          - img "Mockup" [ref=e142]
          - img "Mockup" [ref=e143]
          - img "Mockup" [ref=e144]
          - img "Mockup" [ref=e145]
        - generic [ref=e146]:
          - img "Mockup" [ref=e147]
          - img "Mockup" [ref=e148]
          - img "Mockup" [ref=e149]
          - img "Mockup" [ref=e150]
          - img "Mockup" [ref=e151]
          - img "Mockup" [ref=e152]
          - img "Mockup" [ref=e153]
          - img "Mockup" [ref=e154]
          - img "Mockup" [ref=e155]
        - generic [ref=e156]:
          - img "Mockup" [ref=e157]
          - img "Mockup" [ref=e158]
          - img "Mockup" [ref=e159]
          - img "Mockup" [ref=e160]
          - img "Mockup" [ref=e161]
          - img "Mockup" [ref=e162]
          - img "Mockup" [ref=e163]
          - img "Mockup" [ref=e164]
          - img "Mockup" [ref=e165]
      - generic [ref=e166]:
        - generic [ref=e167]:
          - heading "Trusted by Thousands of Users" [level=2] [ref=e168]
          - paragraph [ref=e169]: Join a growing community of individuals and businesses using FunZ to simplify payments, manage finances, and access exciting experiences.
          - generic [ref=e170]:
            - generic [ref=e171]:
              - paragraph [ref=e173]: "4.2"
              - paragraph [ref=e176]: on Google Play
              - img "hand-drawn line" [ref=e177]
            - generic [ref=e178]:
              - paragraph [ref=e180]: "4.6"
              - paragraph [ref=e183]: on App Store
              - img "hand-drawn line" [ref=e184]
        - generic [ref=e185]:
          - region "User reviews" [ref=e186]:
            - generic [ref=e188]:
              - group [ref=e189]:
                - figure [ref=e190]:
                  - paragraph [ref=e191]: Ubulu H.
                  - blockquote [ref=e192]: One of the best Fintech app I have come across, very smooth and good user experience, no lagging buggy interface, wish more people will discover how amazing this app is
              - group [ref=e204]:
                - figure [ref=e205]:
                  - paragraph [ref=e206]: Bwankwot B.
                  - blockquote [ref=e207]: FunZ platform is coming in new and well organized. There are similar platforms but FunZ is quite exceptional, started strong, with good seamless network and other opportunities to make and save money. Great app.
              - group [ref=e219]:
                - figure [ref=e220]:
                  - paragraph [ref=e221]: Cyril A.
                  - blockquote [ref=e222]: This Funz App is really so smooth, instant and easy to navigate. It's a new App, and has more features you wouldn't get on similar Apps. Give it a try and see that it's an all in one App.
              - group [ref=e234]:
                - figure [ref=e235]:
                  - paragraph [ref=e236]: Jack NG.
                  - blockquote [ref=e237]: I won't even lie! buying tickets for events on this app is the coolest thing ever! being able to do entertainment and Fintech on the same app? that's beautiful ❤️ I love the app
              - group [ref=e249]:
                - figure [ref=e250]:
                  - paragraph [ref=e251]: Tukur M.
                  - blockquote [ref=e252]: I love the UI of the FunZ app, it's clean, beautiful, and very appealing to the eyes. Great user experience! I truly enjoy using it
              - group [ref=e264]:
                - figure [ref=e265]:
                  - paragraph [ref=e266]: Williams S.
                  - blockquote [ref=e267]: Seamless money transaction, enables events tickets purchase, savings and a lot more. What an incredible experience.
              - group [ref=e279]:
                - figure [ref=e280]:
                  - paragraph [ref=e281]: Faith O.
                  - blockquote [ref=e282]: The look and feel of the app is pleasing to the eye. I love it!
              - group [ref=e294]:
                - figure [ref=e295]:
                  - paragraph [ref=e296]: Favour C.
                  - blockquote [ref=e297]: Funz app is the best. Banking made easy.
          - group "Testimonial slides" [ref=e311]:
            - button "Show testimonial 1 of 8" [ref=e314] [cursor=pointer]: "01"
            - button "Show testimonial 2 of 8" [ref=e317] [cursor=pointer]: "02"
            - button "Show testimonial 3 of 8" [ref=e320] [cursor=pointer]: "03"
            - button "Show testimonial 4 of 8" [ref=e323] [cursor=pointer]: "04"
            - button "Show testimonial 5 of 8" [ref=e326] [cursor=pointer]: "05"
            - button "Show testimonial 6 of 8" [ref=e329] [cursor=pointer]: "06"
            - button "Show testimonial 7 of 8" [ref=e332] [cursor=pointer]: "07"
            - button "Show testimonial 8 of 8" [ref=e335] [cursor=pointer]: "08"
      - generic [ref=e339]:
        - generic [ref=e340]:
          - heading "Insights, Tips & Opportunities" [level=2] [ref=e341]
          - paragraph [ref=e342]: Stay informed with practical financial advice, product updates, event highlights, and stories designed to help you make the most of your FunZ experience.
        - region "Latest blog posts" [ref=e343]:
          - button "Previous blog posts" [disabled] [ref=e344]
          - button "Next blog posts" [ref=e347] [cursor=pointer]
          - generic [ref=e351]:
            - group [ref=e352]:
              - article [ref=e353]:
                - img "What’s New and Why You Should Update Your FunZ App Today" [ref=e355]
                - generic [ref=e356]:
                  - generic [ref=e357]: Product Updates
                  - paragraph [ref=e358]: 2 minutes read
                  - link "What’s New and Why You Should Update Your FunZ App Today" [ref=e359] [cursor=pointer]:
                    - /url: /blog/whats-new-and-why-you-should-update-your-funz-app-today
                  - paragraph [ref=e360]: We’re excited to share that the latest FunZ app build is officially live on both the Play Store and App Store! This isn’t just a regular bug-fix update. We’ve m
                  - link "Read More" [ref=e361] [cursor=pointer]:
                    - /url: /blog/whats-new-and-why-you-should-update-your-funz-app-today
            - group [ref=e362]:
              - article [ref=e363]:
                - 'img "Building a Brand That Clicks: Inside the Mind of FunZ’s Marketing Manager" [ref=e365]'
                - generic [ref=e366]:
                  - generic [ref=e367]: Stories
                  - paragraph [ref=e368]: 6 minutes read
                  - 'link "Building a Brand That Clicks: Inside the Mind of FunZ’s Marketing Manager" [ref=e369] [cursor=pointer]':
                    - /url: /blog/building-a-brand-that-clicks-inside-the-mind-of-funzs-marketing-manager
                  - paragraph [ref=e370]: Before she was running campaigns and making people scan QR codes for fun and ease, Joyce Ogbajiogu was buried in law books, trying to figure out what life reall
                  - link "Read More" [ref=e371] [cursor=pointer]:
                    - /url: /blog/building-a-brand-that-clicks-inside-the-mind-of-funzs-marketing-manager
            - group [ref=e372]:
              - article [ref=e373]:
                - img "How FunZ Is Redefining QR Code Payments in Nigeria" [ref=e375]
                - generic [ref=e376]:
                  - generic [ref=e377]: Product Updates
                  - paragraph [ref=e378]: 4 minutes read
                  - link "How FunZ Is Redefining QR Code Payments in Nigeria" [ref=e379] [cursor=pointer]:
                    - /url: /blog/how-funz-is-redefining-qr-code-payments-in-nigeria
                  - paragraph [ref=e380]: In the middle of a suya queue. At a tech event on campus. In the hands of a puff-puff vendor at your favourite corner shop. Something powerful is quietly shifti
                  - link "Read More" [ref=e381] [cursor=pointer]:
                    - /url: /blog/how-funz-is-redefining-qr-code-payments-in-nigeria
            - group [ref=e382]:
              - article [ref=e383]:
                - img "We Weren’t Poor. We Just Couldn’t Afford To Misbehave Financially.— Adeife, 25" [ref=e385]
                - generic [ref=e386]:
                  - generic [ref=e387]: Stories
                  - paragraph [ref=e388]: 5 minutes read
                  - link "We Weren’t Poor. We Just Couldn’t Afford To Misbehave Financially.— Adeife, 25" [ref=e389] [cursor=pointer]:
                    - /url: /blog/we-werent-poor-we-just-couldnt-afford-to-misbehave-financially-adeife-25
                  - paragraph [ref=e390]: When you’re scrolling on X and you see takes like, “You don’t owe your parents anything, you didn’t ask to be born” it’s easy to double-tap and move on. B
                  - link "Read More" [ref=e391] [cursor=pointer]:
                    - /url: /blog/we-werent-poor-we-just-couldnt-afford-to-misbehave-financially-adeife-25
            - group [ref=e392]:
              - article [ref=e393]:
                - img "Why Nigerians Don’t Save—and How FunZ Helps" [ref=e395]
                - generic [ref=e396]:
                  - generic [ref=e397]: Events
                  - paragraph [ref=e398]: 3 minutes read
                  - link "Why Nigerians Don’t Save—and How FunZ Helps" [ref=e399] [cursor=pointer]:
                    - /url: /blog/why-nigerians-dont-save-and-how-funz-helps
                  - paragraph [ref=e400]: Saving money in Nigeria right now? It’s starting to feel like a myth. Food is expensive. Transportation fees are crazy. You blink and there’s one new urgent bil
                  - link "Read More" [ref=e401] [cursor=pointer]:
                    - /url: /blog/why-nigerians-dont-save-and-how-funz-helps
            - group [ref=e402]:
              - article [ref=e403]:
                - img "Florence Doesn’t Have a Job, But She Has the Best Lagos Party Life I’ve Seen" [ref=e405]
                - generic [ref=e406]:
                  - generic [ref=e407]: Bank & Boujee
                  - paragraph [ref=e408]: 5 minutes read
                  - link "Florence Doesn’t Have a Job, But She Has the Best Lagos Party Life I’ve Seen" [ref=e409] [cursor=pointer]:
                    - /url: /blog/florence-doesnt-have-a-job-but-she-has-the-best-lagos-party-life-ive-seen
                  - paragraph [ref=e410]: I was working that night. Shots N’ Bikinis — an overnight party at Vogue Beach, Oniru. It was Sunday, April 20th, 2024. Flaming shots, dance circles, guys,
                  - link "Read More" [ref=e411] [cursor=pointer]:
                    - /url: /blog/florence-doesnt-have-a-job-but-she-has-the-best-lagos-party-life-ive-seen
      - generic [ref=e415]:
        - generic [ref=e416]:
          - heading "FAQs" [level=2] [ref=e417]
          - list [ref=e418]:
            - listitem [ref=e419]:
              - button "How do I create an account on FunZ?" [expanded] [ref=e420] [cursor=pointer]
            - listitem [ref=e427]:
              - button "Do I need to complete verification (KYC)?" [ref=e428] [cursor=pointer]
            - listitem [ref=e431]:
              - button "Are there any fees for using FunZ?" [ref=e432] [cursor=pointer]
            - listitem [ref=e435]:
              - button "How fast are transfers on FunZ?" [ref=e436] [cursor=pointer]
            - listitem [ref=e439]:
              - button "Can I send money to other bank accounts?" [ref=e440] [cursor=pointer]
            - listitem [ref=e443]:
              - button "How secure is my FunZ account?" [ref=e444] [cursor=pointer]
            - listitem [ref=e447]:
              - button "How do events work on FunZ?" [ref=e448] [cursor=pointer]
            - listitem [ref=e451]:
              - button "Can I transfer or resend event tickets?" [ref=e452] [cursor=pointer]
            - listitem [ref=e455]:
              - button "What happens if an event is cancelled?" [ref=e456] [cursor=pointer]
            - listitem [ref=e459]:
              - button "How do I contact FunZ support?" [ref=e460] [cursor=pointer]
        - generic [ref=e463]:
          - heading "Answers" [level=2] [ref=e464]
          - generic [ref=e465]:
            - img "mosaic" [ref=e466]
            - generic [ref=e467]:
              - heading "How do I create an account on FunZ?" [level=3] [ref=e474]
              - paragraph [ref=e476]: Download the app and sign up in minutes. You'll complete a quick verification process to secure your account.
      - generic [ref=e478]:
        - heading "Strongly backed by our partners" [level=2] [ref=e479]
        - generic [ref=e480]:
          - img "9PSB logo" [ref=e482]
          - img "Xpress Wallet logo" [ref=e484]
          - img "Providus Bank logo" [ref=e486]
          - img "Monnify logo" [ref=e488]
          - img "Fintava logo" [ref=e490]
          - img "Fidelity Bank logo" [ref=e492]
      - generic [ref=e493]:
        - generic [ref=e494]:
          - heading "In every moment, a spark of fun. On every screen, a world to win." [level=2] [ref=e495]
          - paragraph [ref=e496]: Take control of your finances, discover exciting events, and access powerful tools designed for everyday life.
        - generic [ref=e497]:
          - link [ref=e498] [cursor=pointer]:
            - /url: https://apps.apple.com/ng/app/funz/id6738841489
            - img "app store" [ref=e499]
            - generic [ref=e500]:
              - paragraph [ref=e501]: Download on the
              - paragraph [ref=e502]: App Store
          - link [ref=e503] [cursor=pointer]:
            - /url: https://play.google.com/store/apps/details?id=com.funzmobile.app&pcampaignid=web_share
            - img "app store" [ref=e504]
            - generic [ref=e505]:
              - paragraph [ref=e506]: Download on the
              - paragraph [ref=e507]: Google Play
        - generic [ref=e508]:
          - img "QR Code" [ref=e510]
          - paragraph [ref=e511]: Scan to Download
  - contentinfo [ref=e512]:
    - generic [ref=e513]:
      - generic [ref=e514]:
        - heading "Stay Ahead with FunZ" [level=2] [ref=e515]
        - paragraph [ref=e516]: Get product updates, financial tips, event announcements, and exclusive opportunities delivered directly to your inbox.
      - generic [ref=e517]:
        - textbox "Email address" [ref=e519]:
          - /placeholder: Enter your email address
        - button "Subscribe to mailing list" [ref=e521] [cursor=pointer]:
          - img "abstract icon"
        - generic [ref=e522]:
          - paragraph [ref=e523]: COMPANY
          - list [ref=e524]:
            - listitem [ref=e525]:
              - link "About Us" [ref=e527] [cursor=pointer]:
                - /url: /our-story
            - listitem [ref=e528]:
              - link "Reach Out to Us" [ref=e530] [cursor=pointer]:
                - /url: /contact-us
            - listitem [ref=e531]:
              - link "Privacy Policy" [ref=e533] [cursor=pointer]:
                - /url: /privacy-policy
            - listitem [ref=e534]:
              - link "Terms & Conditions" [ref=e536] [cursor=pointer]:
                - /url: /terms-and-conditions
            - listitem [ref=e537]:
              - link "Agent Terms" [ref=e539] [cursor=pointer]:
                - /url: /agent-terms
        - generic [ref=e540]:
          - paragraph [ref=e541]: PRODUCTS
          - list [ref=e542]:
            - listitem [ref=e543]:
              - link "Send and Receive" [ref=e545] [cursor=pointer]:
                - /url: /send-and-receive
            - listitem [ref=e546]:
              - link "Pay Bills" [ref=e548] [cursor=pointer]:
                - /url: /pay-bills
            - listitem [ref=e549]:
              - link "Payment Gateway" [ref=e551] [cursor=pointer]:
                - /url: https://payment.funzweb.com/
            - listitem [ref=e552]:
              - link "FunZ Suites" [ref=e554] [cursor=pointer]:
                - /url: https://www.funzsuites.com/
            - listitem [ref=e555]:
              - link "FunZ Edu" [ref=e557] [cursor=pointer]:
                - /url: https://www.funzedupay.com/
            - listitem [ref=e558]:
              - generic [ref=e559]:
                - generic [ref=e560]: FunZ Cards
                - generic [ref=e561]: Coming Soon
        - generic [ref=e562]:
          - paragraph [ref=e563]: RESOURCES
          - list [ref=e564]:
            - listitem [ref=e565]:
              - link "Blog" [ref=e567] [cursor=pointer]:
                - /url: /blog?filter=view-all
            - listitem [ref=e568]:
              - link "Careers" [ref=e570] [cursor=pointer]:
                - /url: /jobs
            - listitem [ref=e571]:
              - link "FAQs" [ref=e573] [cursor=pointer]:
                - /url: /faq
        - generic [ref=e574]:
          - paragraph [ref=e575]: COMMUNITY
          - list [ref=e576]:
            - listitem [ref=e577]:
              - link "Referral" [ref=e579] [cursor=pointer]:
                - /url: /invite
            - listitem [ref=e580]:
              - link "Whatsapp Community" [ref=e582] [cursor=pointer]:
                - /url: https://wa.me/+2349160143868
        - link "abstract icon Facebook" [ref=e584] [cursor=pointer]:
          - /url: https://www.facebook.com/profile.php?id=61559510318630
          - img "abstract icon"
          - generic [ref=e585]: Facebook
        - link "abstract icon Instagram" [ref=e587] [cursor=pointer]:
          - /url: https://www.instagram.com/funz.ng?igsh=NGJ2cGJwNWRmMHZ4
          - img "abstract icon"
          - generic [ref=e588]: Instagram
        - link "abstract icon Tiktok" [ref=e590] [cursor=pointer]:
          - /url: https://www.tiktok.com/@funz_ng?_t=8nWbV11YNAU&_r=1
          - img "abstract icon"
          - generic [ref=e591]: Tiktok
        - link "abstract icon Twitter (X)" [ref=e593] [cursor=pointer]:
          - /url: https://twitter.com/FunZ_ng
          - img "abstract icon"
          - generic [ref=e594]: Twitter (X)
        - link "abstract icon Linkedin" [ref=e596] [cursor=pointer]:
          - /url: https://www.linkedin.com/company/funz-finance/
          - img "abstract icon"
          - generic [ref=e597]: Linkedin
        - link "abstract icon Spotify" [ref=e599] [cursor=pointer]:
          - /url: https://Creators.spotify.com/pod/show/funz-ng
          - img "abstract icon"
          - generic [ref=e600]: Spotify
        - link "abstract icon Youtube" [ref=e602] [cursor=pointer]:
          - /url: http://www.youtube.com/@FunZ_NG
          - img "abstract icon"
          - generic [ref=e603]: Youtube
        - link "abstract icon Snapchat" [ref=e605] [cursor=pointer]:
          - /url: https://www.snapchat.com/add/funz_ng?share_id=tVORRA12P1M&locale=en-GB
          - img "abstract icon"
          - generic [ref=e606]: Snapchat
        - link "abstract icon info@funzweb.com" [ref=e609] [cursor=pointer]:
          - /url: mailto:info@funzweb.com
          - img "abstract icon"
          - generic [ref=e610]: info@funzweb.com
        - link "abstract icon 0916 014 3868" [ref=e612] [cursor=pointer]:
          - /url: https://wa.me/+2349160143868
          - img "abstract icon"
          - generic [ref=e613]: 0916 014 3868
      - generic [ref=e615]:
        - link [ref=e616] [cursor=pointer]:
          - /url: /
          - img "FunZ" [ref=e617]
        - generic [ref=e618]:
          - paragraph: FunZ
          - paragraph [ref=e619]: FunZ is an innovative platform, offering financial services to individuals and businesses. The platform also bridges the gap between event organizers and their potential attendees, enhancing and creating a seamless experience for individuals who aim to explore and create long-lasting memories.
          - paragraph [ref=e620]: Copyright © 2026 FunZ
          - paragraph [ref=e621]: 148/150, Bode Thomas street, Surulere, Lagos | No 6 New Site Road Oji Urban Market, Oji River, Enugu, Nigeria
  - alert [ref=e622]
  - generic [ref=e624]:
    - generic [ref=e625]:
      - img "cookie" [ref=e626]
      - paragraph [ref=e627]:
        - text: This website uses cookies to optimize your experience and to provide us insight on how to interact with the site. All information shared with us through cookies are secure and covered by our data privacy obligations. Learn more in our
        - link "Privacy Policy." [ref=e628] [cursor=pointer]:
          - /url: /privacy-policy
    - generic [ref=e629]:
      - button "Accept Cookies" [ref=e630] [cursor=pointer]
      - button [ref=e631] [cursor=pointer]:
        - img "Reject cookies" [ref=e632]
```

# Test source

```ts
  1   | // tests/pages/UI/FooterLinks.ts
  2   | 
  3   | import { Page, Locator, expect } from '@playwright/test';
  4   | 
  5   | export class FooterLinks {
  6   |   readonly page: Page;
  7   |   
  8   |   // Main footer links
  9   |   readonly funzAppLink: Locator;
  10  |   readonly sendReceiveMoneyLink: Locator;
  11  |   readonly payBillsLink: Locator;
  12  |   readonly savingsCalculatorLink: Locator;
  13  |   readonly blogLink: Locator;
  14  |   readonly careersLink: Locator;
  15  |   readonly reachOutToUsLink: Locator;
  16  |   readonly faqsLink: Locator;
  17  |   readonly aboutLink: Locator;
  18  |   
  19  |   // Legal links
  20  |   readonly termsConditionsLink: Locator;
  21  |   readonly privacyPolicyLink: Locator;
  22  |   
  23  |   // Social media links
  24  |   readonly facebookLink: Locator;
  25  |   readonly twitterLink: Locator;
  26  |   readonly instagramLink: Locator;
  27  |   readonly linkedinLink: Locator;
  28  |   readonly tiktokLink: Locator;
  29  |   readonly youtubeLink: Locator;
  30  |   readonly snapchatLink: Locator;
  31  |   readonly spotifyLink: Locator;
  32  | 
  33  |   constructor(page: Page) {
  34  |     this.page = page;
  35  |     
  36  |     // Main footer links (selectors from your original script)
  37  |     this.funzAppLink = page.getByRole('link', { name: 'Funz App', exact: true });
  38  |     this.sendReceiveMoneyLink = page.getByRole('link', { name: 'Send and Receive Money' });
  39  |     this.payBillsLink = page.getByRole('link', { name: 'Pay Bills' });
  40  |     this.savingsCalculatorLink = page.getByRole('link', { name: 'Savings Calculator' });
  41  |     this.blogLink = page.getByRole('contentinfo').getByRole('link', { name: 'Blog' });
  42  |     this.careersLink = page.getByRole('link', { name: 'Careers' });
  43  |     this.reachOutToUsLink = page.getByRole('link', { name: 'Reach out to us' });
  44  |     this.faqsLink = page.getByRole('link', { name: 'FAQs' });
  45  |     this.aboutLink = page.getByRole('link', { name: 'About' });
  46  |     
  47  |     // Legal links
  48  |     this.termsConditionsLink = page.getByRole('link', { name: 'Terms and Conditions' });
  49  |     this.privacyPolicyLink = this.page.getByRole('link', { name: 'Privacy Policy', exact: true });
  50  |     
  51  |     // Social media links (adjust selectors as needed)
  52  |     this.facebookLink = page.getByRole('link', { name: /facebook/i });
  53  |     this.twitterLink = page.locator('a[title*="twitter"]').or(page.getByRole('link', { name: /twitter/i }));
  54  |     this.instagramLink = page.getByRole('link', { name: /instagram/i });
  55  |     this.linkedinLink = page.getByRole('link', { name: /linkedin/i });
  56  |     this.tiktokLink = page.locator('a[title*="tiktok"]').or(page.getByRole('link', { name: /tiktok/i }));
  57  |     this.youtubeLink = page.getByRole('link', { name: /youtube/i });
  58  |     this.snapchatLink = page.getByRole('link', { name: /snapchat/i });
  59  |     this.spotifyLink = page.locator('a[title*="spotify"]').or(page.getByRole('link', { name: /spotify/i }));
  60  |   }
  61  | 
  62  |   // Main footer link methods (URL assertion inside each)
  63  |   async clickFunzApp() {
  64  |     await this.funzAppLink.click();
  65  |     await expect(this.page).toHaveURL(/\/funz-app/);
  66  |   }
  67  |   async clickSendReceiveMoney() {
  68  |     await this.sendReceiveMoneyLink.click();
  69  |     await expect(this.page).toHaveURL(/\/transaction/);
  70  |   }
  71  |   async clickPayBills() {
  72  |     await this.payBillsLink.click();
  73  |     await expect(this.page).toHaveURL(/\/pay-bills/);
  74  |   }
  75  |   async clickSavingsCalculator() {
  76  |     await this.savingsCalculatorLink.click();
  77  |     await expect(this.page).toHaveURL(/\/savings-calculator/);
  78  |   }
  79  |   async clickBlog() {
  80  |     await this.blogLink.click();
  81  |     await expect(this.page).toHaveURL(/\/blog\?filter=view-all/);
  82  |   }
  83  |   async clickCareers() {
  84  |     await this.careersLink.click();
  85  |     await expect(this.page).toHaveURL(/\/jobs/);
  86  |   }
  87  |   async clickReachOutToUs() {
  88  |     await this.reachOutToUsLink.click();
  89  |     await expect(this.page).toHaveURL(/\/contact-us/);
  90  |   }
  91  |   async clickFaqs() {
  92  |     await this.faqsLink.click();
  93  |     await expect(this.page).toHaveURL(/\/faq/);
  94  |   }
  95  |   async clickAbout() {
  96  |     await this.aboutLink.click();
  97  |     await expect(this.page).toHaveURL(/\/our-story/);
  98  |   }
  99  |   async clickTermsConditions() {
> 100 |     await this.termsConditionsLink.click();
      |                                    ^ Error: locator.click: Test timeout of 60000ms exceeded.
  101 |     await expect(this.page).toHaveURL(/\/terms-and-conditions/);
  102 |   }
  103 |   async clickPrivacyPolicy() {
  104 |     await this.privacyPolicyLink.click();
  105 |     await expect(this.page).toHaveURL(/\/privacy-policy/);
  106 |   }
  107 | 
  108 |   // Helper for links that open in a new tab
  109 |   private async clickNewTab(link: Locator) {
  110 |     const [newPage] = await Promise.all([
  111 |       this.page.context().waitForEvent('page'),
  112 |       link.click(),
  113 |     ]);
  114 |     await newPage.waitForLoadState();
  115 |     return newPage;  // Return the new page instead of closing
  116 |   }
  117 | 
  118 |   // Helper for links that navigate the same tab (e.g., TikTok)
  119 |   private async clickSameTab(link: Locator, expectedUrlPattern: RegExp) {
  120 |     await link.click();
  121 |     await expect(this.page).toHaveURL(expectedUrlPattern);
  122 |   }
  123 | 
  124 |   // Social media click methods
  125 |   async clickFacebook() { return this.clickNewTab(this.facebookLink); }
  126 |   async clickTwitter() { return this.clickNewTab(this.twitterLink); }
  127 |   async clickInstagram() { return this.clickNewTab(this.instagramLink); }
  128 |   async clickLinkedin() { return this.clickNewTab(this.linkedinLink); }
  129 |   async clickYoutube() { return this.clickNewTab(this.youtubeLink); }
  130 |   async clickSnapchat() { return this.clickNewTab(this.snapchatLink); }
  131 |   async clickSpotify() { return this.clickNewTab(this.spotifyLink); }
  132 |   
  133 |   // TikTok navigates in the same tab
  134 |   async clickTiktok() {
  135 |     await this.clickSameTab(this.tiktokLink, /tiktok\.com/);
  136 |   }
  137 | }
```