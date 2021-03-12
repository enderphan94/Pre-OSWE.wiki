Pre-OSWE wiki!

# What to learn before AWAE
* [Web Languages](https://github.com/enderphan94/Pre-OSWE/wiki/Web-Languages)

* [Web Vuls](https://github.com/enderphan94/Pre-OSWE/wiki/Web-Vuls)

# What to read
Other resources:
* [Secure PHP] (https://www.exploit-db.com/docs/49400)
* [Review-01](https://z-r0crypt.github.io/blog/2020/01/22/oswe/awae-preparation/)

* [Review-02](https://github.com/wetw0rk/AWAE-PREP)

* [Review-02](https://forum.hackthebox.eu/discussion/2646/oswe-exam-review-2020-notes-gifts-inside)

* [HTB Labs](https://docs.google.com/spreadsheets/d/1dwSMIAPIam0PuRBkCiDI88pU3yzrqqHkDtBngUHNCw8/htmlview#)

* [IPPSEC](https://ippsec.rocks/?#)

* [Similar OSWE Labs Videos](https://www.youtube.com/watch?v=NMGsnPSm8iw&list=PLidcsTyj9JXKTnpphkJ310PVVGF-GuZA0)

# What to use
Tools for code-review:

* [Graudit - find potential security flaws in source code](https://github.com/wireghoul/graudit)
 
* [CLOC - counts blank lines, comment lines, and physical lines](https://github.com/AlDanial/cloc)

# Tips for exam 

**Note that these below-mentioned facts are not my comments, I've collected all the tips from other students who passed the exam in other study group (FB, Reddit,..), I apologize for not remembering their names**


Yes, I did it! I just handed in my documentation.

My tips for when you take the exam:

- If you fully understood the lab exercises (including Extra Miles), you're good to go.

- If you have an idea about a potential vulnerability, verify it fast and don't waste more time on it once you are pretty certain that it is in fact not a vulnerability. In my first exam attempt in April I wasted 20 hours on a hinge that turned out to be a complete rabbit hole and then gave up the whole exam with 0 points. The real vulnerabilities left no doubt once I discovered them. (OffSec hides some really well!)

- Prepared statements and O/R mappers don't prevent SQL injections automatically. A developer can still shoot himself in the knee if he uses them wrong.

- If the application uses libraries and frameworks you are not familiar with, take some time to study it first. In the end reading the documentation pays off. (Like so many times.)


Hi

I get my OSWE!. 

My hints

1) Take all extramiles
2) some htb machines actives/retires could help you on the process 
3) When you are doing exercises and exam, try to find the vulnerabilities on a black box way. Just apply the learned lessons for verifications
4) If programming is not for you, complete some challenge about programming 
5) Read all the exam guide
6) If you are not strong in a specific language, again complete some basics challenge with it
7) If you are not strong in a specific vulnerability study about it pretty nice
8) On the exam take care about rabbit holds. There are some vulnerabilities that are visible easy, but if you don't get the exploit, let it go and keep going
9) if you lose the first try, don't give up keep hacking 
10) Burpsuite academy is a good way to learn. Try to take the flags with your own scripts


Just don’t get overwhelmed with the unknown. The class really requires confidence and attention to detail. It’s tempting to try something and then give up when it doesn’t work.

Focus on unauthenticated web app functionality. For the class (and not real life) it’s very limited. Once you exhaust that, it’ll be obvious on what to do, maybe just not how.

Then when you find a flaw, you really need to break the problem down for the sake of the test. Automation is a requirement to pass - but don’t try to keep improving on one script throughout the exam. Prove a concept, then move on. You can piece it together once you have it solved.

I’m not a savvy programmer, but familiarity with at least one language helps navigate source code. You also really should google functions to ensure you understand exactly what they do.


Just passed the exam :) 
Actually that was my 2nd attempt and in my opinion it was a way easier than the 1st one. Hints? 
1. OffSec student materials (when deeply understood) are enough to pass the exam. 
2. However it's good to polish up some stuff on PortSwigger Academy (free) - again - with understanding how/why the exploitation works.
3. Targets are custom, don't waste time on searching for CVEs etc.,
4. I'ts a whitebox course - feel free in changing code, changing content of the database, increasing verbosity errors, debugging etc. 
5. syntax highlighting helps... really :) 
6. spend enough time on attack surface mapping and reconaissance phase - click through the whole application, find all the endpoints, verify your findings with the source code, check if you miss sth.
7. you need to read and understand the code but also  you will need to write some code... yeah, there's a lot of coding required. Be prepared - create stubs/skeletons/snippets before the exam. Python is sufficient but other languagues may help...
8.  remeber to take screenshots and always copy-paste vulnerable pieces of code to your notes. Try to  write the report already during the exam, paying particular attention to the objectives. You will need to document the vulnerability disclosure process (just like in the students lab book, maybe without too much story-telling, sticking up to the facts)
9. last but not least - do not give up - fight till the end of the exam,

FYI - my report has ca. 60 pages total and in my opinion it's enough to describe everything including pasting exploit source-codes, screenshots and the severity rating.

Good luck!


Thank you for approving my request to join the group 😄

After failing my first attempt, I found the following blog post and did some further studying by trying to replicate publicly known vulnerabilities on my own: https://kishanchoudhary.com/OSWE/Journey/OSWE.html

Sharing some insights during my prep for the exam:
1. Make sure you've done the Extra Miles as these really help a LOT

2. PentesterLab & Portswigger's Web Security Academy helped me a lot too!

3. This is sort of "Extra Extra Mile" but - Attempt to replicate not just the Exploitation of the vulnerabilities discussed in the course materials, but also the Vulnerability Discovery - Answer the questions "How was this vulnerability found" and "How would I go about looking for this vulnerability" while targeting both the vulnerabilities discussed in the course materials as well as publicly available exploits (e.g.: CVE-2016-9498)

4. This tweet:
https://twitter.com/frycos/status/1285682730634805250

5. Understanding how to analyze code and automating tasks in Python will help a lot - For me, knowing how to write small scripts with python is essential if you want to pass - You need to submit a full exploit chain after all - the whole point of the Extra Miles is for you to be able to write the whole exploit chain

6. Burpsuite module "Copy As Python-Requests" is wonderful

7. When looking for a vulnerability, creating a list of files that you found interesting (contains vulnerable function, etc.), understanding how those files can be related & how user-controlled parameters reach a certain portion of code makes a big difference.

Many thanks and hope what I shared helps! — with Keem Dreaming.

The Web Application Hacker's Handbook is your friend. The negative part of AWAE course is that they did not include enough methodologies for vulnerability discovery, thus, I strongly recommend reading Chapter 21 from The Web Application Hacker's Handbook , and be comfortable debugging C#, Java, Php, and Javascript, using Burp Suite, dnSpy, JD-GUI, Visual Studio, and writing custom PoC in at least one language :)
