---
title: "When VBA RefreshAll Isn't Importing Updated Access Data"
tags:
  [
    "excel",
    "vba",
    "microsoft",
  ]
published: true
date: "2026-12-14"
---

#### Are your Access records not appearing in Excel even though your VBA RefreshAll code is running? In this article, I share how I fixed this recurring issue by enabling a single Excel connection property!

---

![TN-TXG](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/posts/2026/12-26/img/12-14-26/TN-TXG-155.png?raw=true)

---

### Introduction

As discussed in my previous article, Using Microsoft Copilot as a VBA Development Partner, I’ve revitalized and am currently enhancing a custom program I created to help with truck routing at my company. The program combines Access, Excel, VBA, and Outlook and provides crucial information to the router and management, such as inactive drivers due to expired licenses and medical cards, or those not working for various reasons. The program is very effective because it provides this information immediately, giving the router ample time to make the necessary adjustments.

My latest enhancement adds pickup notes that the router then assigns to individual drivers. Pickups include produce, dairy, supplies, and more from various companies, picked up after drivers complete their daily restaurant deliveries. This system works by selecting the pickup company via a checkbox in an Access database table. The data is then imported into an Excel worksheet and processed with a VBA module.

**Although I modeled this feature after my similar "Drivers Out" feature, "Pickup Notes" wasn't working correctly because some Access records weren't appearing in Excel as expected.**

---

### How the Data is Retrieved

Excel retrieves the data from Access using queries and data connections. For organization, I created a “DATA” sheet in Excel that contains all the data connections. The table below shows the imported pickup notes data.

<table style="min-width: 50px;"><colgroup><col style="min-width: 25px;"><col style="min-width: 25px;"></colgroup><tbody><tr><td colspan="1" rowspan="1"><p>Today's Notes Query</p></td><td colspan="1" rowspan="1"><p></p></td></tr><tr><td colspan="1" rowspan="1"><p></p></td><td colspan="1" rowspan="1"><p></p></td></tr><tr><td colspan="1" rowspan="1"><p>Total:</p></td><td colspan="1" rowspan="1"><p>3</p></td></tr><tr><td colspan="1" rowspan="1"><p><strong>PickupCompany</strong></p></td><td colspan="1" rowspan="1"><p><strong>PickupToday</strong></p></td></tr><tr><td colspan="1" rowspan="1"><p>ASIAN BOK CHOY</p></td><td colspan="1" rowspan="1"><p>TRUE</p></td></tr><tr><td colspan="1" rowspan="1"><p>COLUMBUS FOOD</p></td><td colspan="1" rowspan="1"><p>TRUE</p></td></tr><tr><td colspan="1" rowspan="1"><p>MIZRACHI</p></td><td colspan="1" rowspan="1"><p>TRUE</p></td></tr></tbody></table>

The pickup notes data, along with the rest of the program's data connections, is then handled in VBA modules I wrote. Although the line of code **ActiveWorkbook.RefreshAll** works, I noticed I was still missing newer records in Access.

**DriverNotes VBA Refresh Logic (Excerpt)**

```shell
Sub DriverNotes()
Application.ScreenUpdating = False
ActiveWorkbook.RefreshAll
```

At this point, I consulted Microsoft Copilot to help troubleshoot the problem. I copied the entire “DriverNotes” module in, and Copilot offered several code solutions. But they were not working.

*I then had a sudden déjà vu; I remembered having this data connections-refresh problem before, and that the fix was an Excel setting. Copilot reaffirmed my hunch and helped me to track down the correct setting.*

---

### The Solution

**The solution turned out to be surprisingly simple. In Excel connection properties, I just needed to check a box.**

The VBA code was already calling **RefreshAll**, but the workbook's connection settings were not configured to automatically refresh data when the workbook opened. As a result, some newer Access records were not appearing in Excel as expected, causing the new feature to behave incorrectly.

**Verify Your Connection Settings**

If you're experiencing similar issues with missing Access records in Excel, verify the following:

- Open the **Data** tab in Excel.
- Select **Connections**.
- Choose the appropriate data connection and click **Properties**.
- On the **Usage** tab, locate **Refresh data** **when opening the file**.
- Ensure the checkbox is enabled.
- Save the workbook and reopen it.
- Verify that the latest Access records now appear in Excel.

**In connection properties, enabling "Refresh data when opening the file" resolved the missing-record issue I was experiencing.**

![RefreshDataConnection](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/posts/2026/12-26/img/12-14-26/RefreshDataConnection.png?raw=true)

---

### My other related articles

- [What is Microsoft VBA and Why You Should Learn It](https://selftaughttxg.com/2025/02-25/what-is-microsoft-vba-and-why-you-should-learn-it/)
- [Using Microsoft Copilot as a VBA Development Partner](https://selftaughttxg.com/2026/11-26/using-microsoft-copilot-as-a-vba-development-partner/)
- [Beginner’s Guide to Customizing VBA: Code Editor Colors and More](https://selftaughttxg.com/2025/03-25/beginner's-guide-to-customizing-vba:-code-editor-colors-and-more/)
- [Simplifying VBA Debugging: Real-Time Insights with Immediate and Locals Windows](https://selftaughttxg.com/2025/03-25/simplifying-vba-debugging-real-time-insights-with-immediate-and-locals-windows/)
- [From JavaScript to VBA: Navigating Variable Declaration and Management](https://selftaughttxg.com/2025/03-25/from-javascript-to-vba-navigating-variable-declaration-and-management/)

---

![HTML-ATT](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/src/images/HTML-ATT.png?raw=true)

#### Be sure to listen to the HTML All The Things Podcast!

📝 *I also write articles for the HTML All The Things Podcast, which you can read on their website:* [*https://www.htmlallthethings.com/*](https://www.htmlallthethings.com/)*.*

---

![torc_ambassador-ML](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/src/images/torc_ambassador-ML.png?raw=true)

*Torc is an AI-powered platform and vibrant global network that connects skilled professionals with top opportunities and forward-thinking companies. If you’re interested in joining, you can create a free profile using my referral link:* [*https://platform.torc.dev/#/r/b5QZ7k5h/cp*](https://platform.torc.dev/#/r/b5QZ7k5h/cp)*.*

---

### Affiliate & Discount Links!

![CodeMonkey-TryForFree](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/src/images/CodeMonkey-TryForFree.jpeg?raw=true)

**With CodeMonkey, learning can be all fun and games!** CodeMonkey turns education into an engaging experience, helping children evolve from tech consumers to creators. Try CodeMonkey's **FREE trial** and spark a love of coding!

*To learn more about CodeMonkey, you can read my detailed* [*review article*](https://selftaughttxg.com/2025/02-25/inspiring-young-coders-how-codemonkey-turns-kids-into-tech-creators/)*!*

**Affiliate Links:**

- [Sign Up for Parents](https://codemonkey.sjv.io/c/5987452/919057/12259)
- [Sign Up for Teachers](https://codemonkey.sjv.io/c/5987452/919060/12259)

---

![Scrimba_Banner](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/src/images/Scrimba_Banner.png?raw=true)

### Advance your career with a 20% (OR MORE) discount on Scrimba Pro using this [affiliate link](https://scrimba.com/?via=MichaelLarocca)!

Become a hireable developer with Scrimba Pro! Discover a world of coding knowledge with full access to all courses, hands-on projects, and a vibrant community. Read [my article](https://selftaughttxg.com/2021/06-21/06-07-21/) to learn more about my experience with Scrimba and how it helps many become confident, well-prepared web developers!

###### *Disclosure: This article contains affiliate links. I will earn a commission from any purchases made through these links at no extra cost to you. Your support helps me continue creating valuable content. Thank you!*

---

### Conclusion

Occasionally, when working with MS Office-connected data, you may run into missing-record issues. And sometimes, it may not be a problem with your VBA code, but instead with a connection setting. If your VBA RefreshAll code is not displaying updated records in Excel as expected, first try enabling the "Refresh data when opening the file" option in Excel's connection properties.

If you're also maintaining legacy Access and Excel applications as I am, don't forget to look beyond the VBA code. Connection properties, workbook settings, and other configuration options can affect how your application behaves just as much.

Another takeaway is how useful Microsoft Copilot can be as a VBA development partner. Copying your VBA code into Copilot and thoroughly explaining your intended results can streamline your troubleshooting process, whether the solution involves configuration settings or VBA code!

---

**Let’s connect! I’m active on** [**LinkedIn**](https://www.linkedin.com/in/michaeljudelarocca/) **and** [**X**](https://twitter.com/MikeJudeLarocca)**.**

![Logo-White-Slogan](https://github.com/MichaelLarocca/blog-michael-jude-larocca/blob/main/src/images/Logo-White-Slogan.jpg?raw=true)

---

###### *Did enabling "Refresh data when opening the file" solve your issue? Do you have other data connection troubleshooting tips for VBA developers? Please share the article and comment!*

---
