---
title: "Updating Twitter Icons to X in an Older Gatsby Blog"
tags:
  [
    "github",
    "tutorial",
    "javascript",
    "react",
    "twitter",
  ]
published: true
date: "2026-12-21"
---

#### Does your older Gatsby blog still show the Twitter bird? I share how an icon update led to a React Icons build error, and how reusing my blog's SVG code helped me solve the problem without an upgrade!

---

![TN-TXG-156](img/12-21-26/TN-TXG-156.png?raw=true)

---

### SVG Twitter to X

For the upcoming year, now that I have made a New Year's resolution to write articles again, I decided to fine-tune my Gatsby blog. Specifically, changing the default Twitter icons to modern X ones. Should be simple, right?

**The Tech Tags**

I got off to a good start by following my Gatsby starter blog's README, which explains how to use the Simple Icons website to add SVGs to Tech Tags. I already had a Twitter label in my `config.js` file, so all I had to do was replace the SVG path stored in the name property with the new X logo's SVG path. And it worked!

```json
{
  tag: "twitter",
  tech: "",
  name:
    "M14.234 10.162 22.977 0h-2.072l-7.591 8.824L7.251 0H.258l9.168 13.343L.258 24H2.33l8.016-9.318L16.749 24h6.993zm-2.837 3.299-.929-1.329L3.076 1.56h3.182l5.965 8.532.929 1.329 7.754 11.09h-3.182z",
  size: 20,
  color: "#FFFFFF",
},  
```

**The Sidebar Social Links**

Now it was time to change the social link Twitter logo, located on my blog's sidebar. However, I soon discovered that these icons are handled differently from the Tech Tags; they are imported from the React Icons library.

After inspecting the sidebar's code, I discovered a file named `SocialLinks.js`. Specifically, the Twitter icon was imported using `FaTwitterSquare` from react-icons/fa. So now the logical solution was to just import the new X logo, replacing the old `FaTwitterSquare` one. But then I ran into a potential compatibility issue with my older version of React Icons.

---

### Running Into Versioning Issues

In the React Icons library's Simple Icons collection, I found an X logo component named `SiX`. So I needed to import this component to replace the old Twitter one.

**The new import looked like this:**

```javascript
import { SiX } from "react-icons/si"
```

To save time and avoid re-downloading my Gatsby blog's repository, I opted to make the changes directly on GitHub. Obviously, with this method, there is no immediate way to see my results. So I took a quick side trip to CodePen and successfully returned SVG data, so I thought I was on the right track. However, after updating my GitHub repository, Netlify failed to build my website.

**The build log reported:**

```shell
Minified React error #130
```

This error indicates that React encountered something it couldn't recognize as a valid element or component. So, what went wrong? After investigating my project's `package.json` file, I discovered something important:

```shell
react-icons": "^3.11.0"
```

My Gatsby blog was using an older version of React Icons, which likely didn't include the newer `SiX` component. I considered upgrading React Icons, but I didn't want to introduce additional compatibility problems into my older Gatsby project just to replace one icon. Instead, I decided to look into another approach.

---

### Finding a Solution in Existing Code

Ditching the idea of upgrading React Icons for fear of breaking the Gatsby blog, I inspected my live website with Developer Tools (Ctrl + Shift + I) to see how the Twitter and other social icons were rendered. I clearly saw how the SVG path was being rendered, but I still needed to locate the corresponding code in my repo.

**Example of the initial SVG implementation:**

```json
<a class="text-secondary" href="https://twitter.com/MikeJudeLarocca"><span title="X"><svg role="img" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" width="20" height="20" style="fill:#FFFFFF"><path d="M14.234 10.162 22.977 0h-2.072l-7.591 8.824L7.251 0H.258l9.168 13.343L.258 24H2.33l8.016-9.318L16.749 24h6.993zm-2.837 3.299-.929-1.329L3.076 1.56h3.182l5.965 8.532.929 1.329 7.754 11.09h-3.182z"></path></svg></span></a>
```

**I started by examining three relevant files:**

- **config.js**: Stores the SVG path data used by the Tech Tags.
- **TechTags.js**: Passes the configured tag information to the TechTag component.
- **TechTag.js:** Uses SVG elements to display the icons.

After reviewing these files, I had a better understanding of how my blog displayed custom SVG icons without relying on React Icons. So, why not use the same approach for the sidebar? I just needed to insert the SVG directly into my existing SocialLinks.js file to reuse the X logo's SVG path that was already working in the Tech Tags (no dependency upgrade needed)!

*Although I made the correct changes in GitHub's editor, the next deployment still failed because I forgot to save and commit them! I triggered the deployment manually on Netlify, instead of letting it auto-deploy via commits on GitHub as I usually do. Always save your work!*

When the saved changes deployed, I initially had a slight SVG color problem because the icon was the same white color as the webpage's background. So I inspected the page again to see what grayish color the other social icons used. Once I changed the hard-coded white color (#FFFFFF) to currentColor, which uses the element's text color, the new X logo was visible. After a few minor adjustments to match the size of the other sidebar icons, I was finally done!

---

### My other related articles

- [When Your Gatsby Blog Breaks After Months of Inactivity](https://selftaughttxg.com/2026/12-26/when-your-gatsby-blog-breaks-after-months-of-inactivity/)
- [How to Integrate Font Awesome Icons into React Applications](https://selftaughttxg.com/2023/10-23/how-to-integrate-font-awesome-icons-into-react-applications/)
- [Software Versioning: A Developer's Guide to Semantic and GitHub Releases](https://selftaughttxg.com/2025/05-25/software-versioning-a-developers-guide-to-semantic-and-github-releases/)
- [Create a React Project, Push It to GitHub, and Deploy With Netlify, From the Command Line](https://selftaughttxg.com/2023/03-23/create-a-react-project-push-it-to-github-and-deploy-with-netlify-from-the-command-line/)
- [A Guide to Better Code Organization in JavaScript Through File Separation](https://selftaughttxg.com/2025/11-25/a-guide-to-better-code-organization-in-javascript-through-file-separation/)

---

![HTML-ATT](../../../src/images/HTML-ATT.png?raw=true)

#### **Be sure to listen to the HTML All The Things Podcast!**

📝 I also write articles for the HTML All The Things Podcast, which you can read on their website: <https://www.htmlallthethings.com/>.

---

![torc_ambassador-ML](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/src/images/torc_ambassador-ML.png?raw=true align="center")

Torc is an AI-powered platform and vibrant global network that connects skilled professionals with top opportunities and forward-thinking companies. If you’re interested in joining, you can create a free profile using my referral link: <https://platform.torc.dev/#/r/b5QZ7k5h/cp>.

---

### Affiliate & Discount Links!

![CodeMonkey-TryForFree](../../../src/images/CodeMonkey-TryForFree.jpeg?raw=true)

With CodeMonkey, learning can be all fun and games! CodeMonkey turns education into an engaging experience, helping children evolve from tech consumers to creators. Try CodeMonkey's FREE trial and spark a love of coding!

***To learn more about CodeMonkey, you can read my detailed*** [review article](https://selftaughttxg.com/2025/02-25/inspiring-young-coders-how-codemonkey-turns-kids-into-tech-creators/)***!***

**Affiliate Links:**

- [Sign Up for Parents](https://codemonkey.sjv.io/c/5987452/919057/12259)
- [Sign Up for Teachers](https://codemonkey.sjv.io/c/5987452/919060/12259)

---

![Scrimba_Banner](../../../src/images/Scrimba_Banner.png?raw=true)

### Advance your career with a 20% (or more) discount on Scrimba Pro using this [affiliate link](https://scrimba.com/?via=MichaelLarocca)!

Become a hireable developer with Scrimba Pro! Discover a world of coding knowledge with full access to all courses, hands-on projects, and a vibrant community. Read [my article](https://selftaughttxg.com/2021/06-21/06-07-21/) to learn more about my experience with Scrimba and how it helps many become confident, well-prepared web developers!

###### *Disclosure: This article contains affiliate links. I will earn a commission from any purchases made through these links at no extra cost to you. Your support helps me continue creating valuable content. Thank you!*

---

### Conclusion

What started as a simple Twitter-to-X icon update became a valuable lesson in maintaining an older Gatsby application. The first step was cracking open the hood to see how my blog works. It turned out the Twitter logo was being displayed using two different approaches: custom SVG paths from Simple Icons and components from the React Icons library.

The blog’s Tech Tags, which use an SVG from the Simple Icons website, were a simple fix: changing the old Twitter SVG path to the new X one. However, replacing the sidebar's Twitter icon using React Icons proved more troublesome.

The React Icons version in my Gatsby blog likely didn't include the newer X logo component. To avoid potentially introducing new deployment problems, I resolved this issue with “outside-the-box thinking” by bypassing the React Icons library and inserting a custom SVG directly into my sidebar component.

In coding, there is always more than one solution. When you have a clear goal for an update and understand how a project works, you may find the solution you're looking for is already in your existing code!

---

**Let’s connect! I’m active on** [LinkedIn](https://www.linkedin.com/in/michaeljudelarocca/) **and** [X](https://twitter.com/MikeJudeLarocca).

![Logo-White-Slogan](../../../src/images/Logo-White-Slogan.jpg?raw=true)

---

###### *Have you ever encountered compatibility issues when updating an older application? Or discovered that the solution was already in your existing code? Please share the article and comment*

---
