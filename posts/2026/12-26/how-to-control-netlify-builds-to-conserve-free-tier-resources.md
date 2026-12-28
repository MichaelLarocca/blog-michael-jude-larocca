---
title: "How to Control Netlify Builds to Conserve Free-Tier Resources"
tags:
  [
    "github",
    "tutorial",
    "project",
  ]
published: true
date: "2026-12-28"
---
#### Want to conserve your free Netlify build minutes? Every edit to my Gatsby blog triggered another unnecessary build. Here's how you can take control of automatic builds and conserve free-tier resources!

---

![TXG-157](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/posts/2026/12-26/img/12-28-26/TN-TXG-157.png?raw=true align="center")

---

### Too Many Netlify Builds!

When I first decided to start a blog, I wanted to create something unique, with my own domain name and a distinctive style. Through my research, I learned about the benefits of maintaining control over my articles by publishing them on my own website first, with the option to republish them on other platforms using canonical links for broader reach.

*Creating my own blog came with challenges, which I saw as a good learning opportunity. The Gatsby Starter Developer Diary template was the answer for me, as its name literally spelled out what I wanted to do!*

**It wasn't easy, but after a few days of heavy trial and error, I deployed my website using three technologies:**

- **Gatsby:** A React-based framework that generates my website.
- **GitHub:** Hosts my repository containing the source code and Markdown articles.
- **Netlify:** Builds my Gatsby project and hosts the resulting website.

I would first write my articles by hand with paper and pencil. I even created my own Self-Taught TXG stationery, complete with my blog's logo, making the writing process more enjoyable. Once my blog was up and running, I rewrote and edited my articles directly in GitHub's Markdown editor. With automatic deployments enabled, Netlify built and deployed my website whenever I committed changes to my connected GitHub repository. With this method, I could see all of my changes and have my work live on the website. I wasn’t concerned about viewers because there were pretty much none, and my changes were minimal. This workflow was great at first, but as my blog grew, I noticed builds were taking longer. Even small corrections, such as fixing grammar or updating a link, triggered another build.

**When I investigated why my builds were taking longer, I noticed something for the first time: a limited number of monthly build minutes! Each commit pushed to my connected GitHub branch triggered another Netlify build. Even minor changes started a new production build, consuming more of my free-tier build-minute allowance. That's when I realized the workflow I initially created needed to change.**

---

![Team Builds Status](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/posts/2026/12-26/img/12-28-26/TeamBuildsStatus.png?raw=true align="center")

###### *My Netlify Starter Legacy account showing 146 of 300 build minutes used during the December 12 to January 11, 2027 usage period.*

---

### Understanding Production Builds

So, what are production builds? As a self-taught programmer, I was still learning how GitHub, Gatsby, and Netlify worked together. Admittedly, after the initial challenge of setting up my blog, I wanted to focus on writing rather than continuously maintaining the website.

A production build prepares a website or application for its intended audience. For my Gatsby blog, this means generating the files Netlify uses to publish the finished site.

I eventually learned that **committing changes, building a website, and deploying it are three separate operations.**

- **Commit:** Records a snapshot of changes in my GitHub repository.
- **Build**: Gatsby processes my website's source files and generates the production website.
- **Deploy:** Netlify publishes the generated website files, making them available online.

The problem was that my automatic deployment configuration connected all three operations. Even minor corrections triggered another production build, consuming resources when I wasn't ready to publish. Although Gatsby and Netlify can use caching to improve build performance, builds still require resources.

*Fortunately, I discovered that Netlify allowed me to control when those builds occurred!*

---

### Taking Control of My Netlify Builds

After researching my options, I discovered that Netlify lets you stop automatic builds without disconnecting a GitHub repository. This meant I could continue editing and committing changes without triggering unnecessary builds!

**To access the build settings in Netlify, navigate to:**

1. **Project configuration**
2. **Developer settings**
3. **Build settings**
4. Select **Configure**
5. Change **Build status** to **Stopped builds**

**Remember to choose Stopped builds for build minute savings!**

**My Final Exclamation Mark Trick!**

Over time, my writing workflow evolved. I now use Grammarly to draft articles, Hashnode to prepare Markdown, and GitHub to host my repository. However, my method of controlling Netlify builds remained the same.

*To keep track of my final edits, I developed a simple trick: leaving out the last exclamation mark (!) in my Markdown articles until I was ready to publish. When I add it and commit the change to GitHub, Netlify builds and deploys my updated Gatsby website. Of course, the exclamation mark itself doesn't trigger anything! It's simply my personal reminder that the article is ready to publish.*

**When I'm ready to publish, usually on Monday morning, I:**

1. Change Netlify to **Active builds.**
2. Make sure automatic publishing is unlocked.
3. Open my completed Markdown article in GitHub.
4. Add the final exclamation mark (`!`).
5. Commit the change.
6. Wait for Netlify to finish deploying, verify the live article, and return Netlify to Stopped builds.

---

![Builds Are Stopped](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/posts/2026/12-26/img/12-28-26/BuildsAreStopped.png?raw=true align="center")

###### *Netlify displaying the "Builds are stopped" status for my Gatsby blog.*

---

### Stopping Builds vs. Stopping Auto Publishing

One important distinction I recently discovered is that Netlify also allows you to lock automatic publishing.

**However, these settings work differently:**

- **Stopped builds:** Prevents Netlify from running new builds, including automatically triggered builds.
- **Auto Publishing Locked:** Allows builds to continue but prevents them from automatically replacing the published website.

**I finally had a workflow that worked for me, allowing me to save my progress without wasting valuable build minutes!**

You can learn more in Netlify's official documentation:

[Stop or activate builds](https://docs.netlify.com/build/configure-builds/stop-or-activate-builds/)

---

### My other related articles

- [When Your Gatsby Blog Breaks After Months of Inactivity](https://selftaughttxg.com/2026/12-26/when-your-gatsby-blog-breaks-after-months-of-inactivity/)
- [Create a React Project, Push It to GitHub, and Deploy With Netlify, From the Command Line](https://selftaughttxg.com/2023/03-23/create-a-react-project-push-it-to-github-and-deploy-with-netlify-from-the-command-line/)
- [Git Basics: A Beginner's Guide to Branches](https://selftaughttxg.com/2025/11-25/git-basics-a-beginners-guide-to-branches/)
- [Updating Twitter Icons to X in an Older Gatsby Blog](https://selftaughttxg.com/2026/12-26/updating-twitter-icons-to-x-in-an-older-gatsby-blog/)
- [How to Create a New GitHub Repository from a Zip File Project](https://selftaughttxg.com/2024/09-24/how-to-create-a-new-github-repository-from-a-zip-file-project/)

---

![HTML-ATT](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/src/images/HTML-ATT.png?raw=true align="center")

#### Be sure to listen to the HTML All The Things Podcast!

📝 *I also write articles for the HTML All The Things Podcast, which you can read on their website:* [*https://www.htmlallthethings.com/*](https://www.htmlallthethings.com/)*.*

---

![torc_ambassador-ML](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/src/images/torc_ambassador-ML.png?raw=true align="center")

*Torc is an AI-powered platform and vibrant global network that connects skilled professionals with top opportunities and forward-thinking companies. If you’re interested in joining, you can create a free profile using my referral link:* [*https://platform.torc.dev/#/r/b5QZ7k5h/cp*](https://platform.torc.dev/#/r/b5QZ7k5h/cp)*.*

---

### Affiliate & Discount Links!

![CodeMonkey-TryForFree](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/src/images/CodeMonkey-TryForFree.jpeg?raw=true align="center")

**With CodeMonkey, learning can be all fun and games!** CodeMonkey turns education into an engaging experience, helping children evolve from tech consumers to creators. Try CodeMonkey's **FREE trial** and spark a love of coding!

*To learn more about CodeMonkey, you can read my detailed* [*review article*](https://selftaughttxg.com/2025/02-25/inspiring-young-coders-how-codemonkey-turns-kids-into-tech-creators/)*!*

**Affiliate Links:**

- [Sign Up for Parents](https://codemonkey.sjv.io/c/5987452/919057/12259)
- [Sign Up for Teachers](https://codemonkey.sjv.io/c/5987452/919060/12259)

---

![Scrimba_Banner](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/src/images/Scrimba_Banner.png?raw=true align="center")

### Advance your career with a 20% (OR MORE) discount on Scrimba Pro using this [affiliate link](https://scrimba.com/?via=MichaelLarocca)!

Become a hireable developer with Scrimba Pro! Discover a world of coding knowledge with full access to all courses, hands-on projects, and a vibrant community. Read [my article](https://selftaughttxg.com/2021/06-21/06-07-21/) to learn more about my experience with Scrimba and how it helps many become confident, well-prepared web developers!

###### *Disclosure: This article contains affiliate links. I will earn a commission from any purchases made through these links at no extra cost to you. Your support helps me continue creating valuable content. Thank you!*

---

### Conclusion

When I first configured Netlify's automatic deployments, I didn't realize that every GitHub commit could trigger another build. What started as a convenient way to preview my articles eventually became a problem when unnecessary builds began draining my limited free-tier build minutes.

After learning how GitHub commits, Gatsby builds, and Netlify deployments work together, I realized that I could stop automatic builds without preventing myself from saving changes! In my new workflow, I activate builds when I'm ready to publish, usually on Monday mornings, and stop them afterward to conserve resources.

Although my experience involves a Gatsby blog, the same principle can apply to other projects using automatic deployments. By controlling when your projects build and deploy, you can continue saving your work, avoid unnecessary resource usage, and publish when you're ready!

---

**Let’s connect! I’m active on** [**LinkedIn**](https://www.linkedin.com/in/michaeljudelarocca/) **and** [**X**](https://twitter.com/MikeJudeLarocca)**.**

![Logo-White-Slogan](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/src/images/Logo-White-Slogan.jpg?raw=true align="center")

---

###### *Do you now better understand the difference between stopping builds and stopping auto publishing? Do you have tips for conserving free-tier resources? Please share the article and comment*

---
