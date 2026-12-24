# Interview Prep <img src="https://media.giphy.com/media/WUlplcMpOCEmTGBtBW/giphy.gif" width="50">

## Table of Contents
- [Purpose of this guide](#purpose-of-this-guide)
- [Applying](#applying)
- [Helpful Links :paperclip:](#misc-helpful-links)
	- [Other Helpful Repos :octocat:](#other-helpful-repos-octocat)
	- [Mock Interview Resources](#mock-interviews)
- [The Behavioral Interview :telephone_receiver:](#the-behavioral-interview)
	- [Questions for an Interviewer :speech_balloon:](#questions-for-an-interviewer)
- [Technical Questions Overview :microscope:](#technical-questions-overview)
	- [Data Structures and Algorithms :crossed_swords:](#data-structures-and-algorithms)
- [Programming Languages :scroll:](programming-languages/README.md)
	- [Python :snake:](programming-languages/README.md#python)
	- [JavaScript](programming-languages/README.md#javascript)
	- [Java :coffee:](programming-languages/README.md#java)
	- [C](programming-languages/README.md#c)
	- [C++](programming-languages/README.md#c-1)
	- [Scala](programming-languages/README.md#scala)
	- [Go](programming-languages/README.md#go)
	- [Rust](programming-languages/README.md#rust)
	- [Bash](programming-languages/README.md#bash)
- [Tools :toolbox:](#tools)
	- [Git :octocat:](#git)
	- [Docker :whale:](#docker)
	- [Node.js](#node-js)
	- [React :electron:](#react)
- [Databases](databases/README.md)
	- [SQL / NoSQL](databases/README.md#sql-and-nosql)
	- [Relational Databases](databases/README.md#relational-databases)
	- [Normalization](databases/README.md#normalization)
- [CI/CD :rocket:](#ci-and-cd)
- [API Design](#api-design)
- [HTTP](#http)
- [AWS :cloud:](#aws)
- [Software Testing :hammer_and_wrench:](#software-testing)
- [Parallel Processing :thread:](#parallel-processing)
- [System Design :building_construction:](#system-design-preparation)
	- [ACID :alembic:](#acid-alembic)
	- [CAP Theorem](#cap-theorem-for-distributed-computing)
	- [SOLID design](#solid)
- [Data, Statistics & Probability :bar_chart:](data-and-stats/README.md)
	- [Statistics and Probability :four_leaf_clover:](data-and-stats/README.md#statistics-and-probability)
	- [Distributions](data-and-stats/README.md#distributions)
	- [Analysis Types](data-and-stats/README.md#analysis-types)
	- [Hypothesis Testing](data-and-stats/README.md#hypothesis-testing)
		- [A/B Testing](data-and-stats/README.md#ab-testing)
	- [Data Cleaning :toilet:](data-and-stats/README.md#data-cleaning)
	- [Spark :sparkles:](data-and-stats/README.md#spark): WIP
- [ML Prep :brain:](ml-prep/README.md)
	- [Evaluation Metrics :dart:](ml-prep/README.md#evaluation-metrics)
- [NLP :writing_hand:](ml-prep/README.md#nlp)
- [TODO](#todo): this is a WIP

-------------

## Purpose of this guide:
<img align="right" height="150" src="https://media0.giphy.com/media/xT9DPIBYf0pAviBLzO/200w.webp?cid=ecf05e47wp3u03qd5ypxxp7zal7yp7fq8m5mvulj0dwk0huw&rid=200w.webp&ct=g">

:open_book: This guide is intended to provide short info snippets on a variety of coding topics and the interview process.  
:warning: This is a work in progress, feel free to contributute.  
:climbing: I hope you pass your interviews, become a better programmer, and land your dream job!!

## Resume Help
:page_with_curl: Look up [Mayuko](https://www.youtube.com/watch?v=J5gy9iqjwXM) and [Ken Jee](https://www.youtube.com/watch?v=DM1eE_Coh6g&list=PL2zq7klxX5ARnFpk83JauioZb5zyxNZek) for the best resume advice.  
General guidelines include: keeping it to one page, demonstrating impact at past positions, fitting your skills to a job, and [demonstrating knowledge](#gaining-experience) of tools and languages. 

## Applying 
- [Best times to apply](https://betterprogramming.pub/the-software-engineering-application-timeline-f0b064927a1f)
- [How recruiting works in tech (video)](https://www.youtube.com/watch?v=1DvPu3BEzZc)
- [How to find Software Engineering job openings (video)](https://www.youtube.com/watch?v=KObiuTFYTkM)

**Motivation** 
* [How to study everyday (video)](https://www.youtube.com/watch?v=kICh_d6tHQk)
* [How to focus on learning (video)](https://www.youtube.com/watch?v=wlCz8nkDNqo)
* :books: Atomic Habbits by James Clear

## How to Land a SWE Internship :climbing:
[Mayuko how to land a SWE internship (video)](https://www.youtube.com/watch?v=LECIcEqHP-4&list=PLIin1ELTMmjYRmbQo_fYwU2vWtaK5CXxp&index=1)  
[Nicholas how to land a SWE internship (video)](https://www.youtube.com/watch?v=DUZbHbntY4c&list=PLIin1ELTMmjYRmbQo_fYwU2vWtaK5CXxp&index=1)  
[Tina Ultimate Guide to a Data Science internship (video)](https://www.youtube.com/watch?v=kO_LUVkKdJM&list=PLIin1ELTMmjYRmbQo_fYwU2vWtaK5CXxp&index=1)

## Last Step
:tada: Congratulations!! :tada:  
[Negotiating an offer (video)](https://www.youtube.com/watch?v=u9BoG1n1948)  
[Levels.fyi](https://www.levels.fyi/?compare=Google,Facebook,Microsoft&track=Software%20Engineer)

## Gaining Experience:
> :star: Creating and working on meaningful personal projects is incredibly important towards demonstrating your experience.

Expanding your resume/portfolio:  
- :brain: [Kaggle](https://www.kaggle.com/)
- Creating a RESTful API
- Web applications (with persistent memory)
- :bar_chart: SQL analysis (tableau, powerbi)
- :octocat: Contributing to [open source](https://github.com/firstcontributions/first-contributions) projects

**Portfolio Resources:**  
[Build a Data Science portfolio playlist (videos)](https://www.youtube.com/watch?v=1aXk2RViq3c&list=PL2zq7klxX5AQ3Dkl7113VO9t1rm3e4FLA)  
[More Data Science portfolio tips (video)](https://www.youtube.com/playlist?list=PL2zq7klxX5ARnFpk83JauioZb5zyxNZek)  
[Software Engineering Projects and tips (video)](https://www.youtube.com/watch?v=n4t_-NjY_Sg)

## Misc helpful links:
- [Leetcode](https://leetcode.com/problemset/all/) - best technical problem source :point_left: **use this!!**
- [Codewars](https://www.codewars.com/kata/search/my-languages?q=&&beta=false&order_by=popularity%20desc): easier problems
- [Mode (SQL)](https://www.thoughtspot.com/sql-tutorial)
- [StrataScratch](https://www.stratascratch.com/)

#### Other Helpful Repos: :octocat:
- [Coding Interview Help](https://github.com/jwasham/coding-interview-university)
- [Related Interview Help Flash Cards](https://github.com/jwasham/computer-science-flash-cards)
- [CS Guide](https://github.com/Olshansk/interview#readme): lots of articles and books
- [A CS Interview Guide](https://github.com/schmatz/cs-interview-guide): very short
- [Interactive Coding Challenges](https://github.com/donnemartin/interactive-coding-challenges)
- [System Design Primer](https://github.com/donnemartin/system-design-primer) :building_construction:
- [The Complete FAANG Preparation](https://github.com/AkashSingh3031/The-Complete-FAANG-Preparation)
- [Data Science Interview Resources](https://github.com/cdeweyx/DS-Career-Resources/blob/master/Interview-Resources.md)
- [Great Big Data Cookbook](https://github.com/andkret/Cookbook) 
- [ML Interview](https://github.com/theainerd/MLInterview) :brain:
- [DevOPs Guide](https://github.com/Tikam02/DevOps-Guide) :whale:
- [Sites Every Programmer Should Visit](https://github.com/sdmg15/Best-websites-a-programmer-should-visit#general-coding-advice)
- [Build Your Own X](https://github.com/codecrafters-io/build-your-own-x)
- [Learning Roadmaps](https://github.com/liuchong/awesome-roadmaps) :world_map:
- [Project Based Learning](https://github.com/practical-tutorials/project-based-learning)
- [Free Programming Books](https://github.com/EbookFoundation/free-programming-books) :books:
  
**Truly Random Articles**  
[How a browser works](https://web.dev/articles/howbrowserswork)  
[Raft Article](https://raft.github.io/)  
[Code Review Best Practices](https://kevinlondon.com/2015/05/05/code-review-best-practices/)  
[A Billion Cheat Sheets on Everything](https://devhints.io/)  
[Google Learning](https://developers.google.com/solutions/catalog)  

**Dev Tool Websites**  
[Color Gradient Generator Website :art:](https://coolors.co/)  
[Hidden Dev Tools Website](https://hiddentools.dev/)  
[Simple Icons](https://simpleicons.org)  
[Shield Badge Creator](https://shields.io)

-----------------

#### Mock interviews:
Places to find another person to practice interview with: :microphone:  
- https://interviewing.io/
- [Pramp (now Exponent Practice)](https://www.tryexponent.com/practice)
- https://www.swecareers.com/mock-interviews
  
**Example Coding Interviews:** :film_projector:  
[Nick White Java Leetcode Playlist](https://www.youtube.com/playlist?list=PLU_sdQYzUj2keVENTP0a5rdykRSgg9Wp-)  
[Google Coding Interview with a normal SWE](https://www.youtube.com/watch?v=rw4s4M3hFfs)  
[JavaScript interview with a Google engineer](https://www.youtube.com/watch?v=10WnvBk9sZc&list=PLIin1ELTMmjYqKAYlb8Ll41c4Dl8PGgTD&index=1)  
[Python interview with a Google engineer: Coin Change](https://www.youtube.com/watch?v=HWW-jA6YjHk&list=PLIin1ELTMmjYqKAYlb8Ll41c4Dl8PGgTD&index=1)

----------------------
<h1 align='center'>The Behavioral Interview</h1><br>

<img align="right" height="170" src="https://media3.giphy.com/media/ES4Vcv8zWfIt2/200w.webp?cid=ecf05e47k6p6wo3scebqr4uv4xgkx9dj7nemk8dsd4prpb21&rid=200w.webp&ct=g">

> :telephone_receiver: Most behavioral interviews are short inquiries into your experience and character.  
> They may throw in some technical 'trivia' questions on things they are looking for.  
> Some behavioral interviews also involve walking through a past project or two. Make sure to maintain good documentation and understand every part of your past projects.

**Tell me about yourself:**  
  - Current Role (your headline) 
  - College  
  - Post College / Current Role  
  - Outside of work (how are you upskilling)  
  - optionally: Career goal and/or a unique fact about yourself  

What do you know about ___ and why did you decide to apply here?  What drew you to us?
- Research company you're applying to, look at:
	- Work environment
	- Growth potential
	- type of work

What makes you a good fit for the company?  

What are the things that are most important to you in a job?

#### Can you tell me about a time that you \_\_\_?  
When answering a question about a past experience it is best to use either a nugget first method or the STAR method to best tell the tale.
> **Nugget first:** Start with a nugget that succincly describes what your response will be about.  
> **STAR** method: Situation / Task -> Action -> Result
	
Tell me about a time where you had to persuade a group of people to make a change.

Describe a conflict you had with a team member. How did you handle the conflict and what was the outcome? 

Tell me about a time where you dealt with ambiguity.

Tell me about a time where you demonstrated leadership skills.  

What do you do when faced with adversity?

How do you handle working under pressure?

Do you enjoy working alone or on a team more?

How would your boss describe you?

Tell me your greatest strength and weakness.

How do you approach a new project and technology? :test_tube:
- Look at similar project examples
- Examine why they used the technology
- Read documentation explaining things
- Get hands on and try tutorials and experiment
	
## Questions for an interviewer: 
:speech_balloon: It is important to ask questions during and at the end of an interview, try one of these:
- What would my normal day look like?
- Can you tell me about whom I will be working with?
- How is mentorship approached?
- What would be your definition of success for this role?
- What is your tech stack?
- Do you enjoy your role in the company? What do you enjoy about your job?
- Do you like your company?
- What brought you to this company?
- Remote work?
- What are the standard working hours?
- How long is the interviewing process?
- What is the growth potential for me?

-------------------

## Technical Questions Overview:

<img align="right" width="170" src="https://media3.giphy.com/media/tn3kTJo4P4y1G/200.webp?cid=ecf05e47z1dyfdba3nld6oshwfb35xzkv5bszqkrviye4x1e&rid=200.webp&ct=g">

> :microscope: A technical interview usually consists of solving two problems infront of another engineer on a whiteboard or through a take home assessment with 3+ problems.  
> It is integral to talk to the interviewer through the problem and your thought process.  
> Understanding Big-O notation will also help you in the interview and to be a better programmer.  
> Learn your [data structures and algorithms!!](#data-structures-and-algorithms)  
> :books: I would suggest using the book Cracking the Coding Interview and [Leetcode](https://leetcode.com/problemset/all/) for technical practice

Here is my problem solving process:
```
1. Listen to the problem and take notes
2. Create a good complex example to walk through by hand
3. Work out a brute force solution, then ask if they want you to implement it
4. Optimize your solution and walk through a few examples (psuedo code if you want)
5. Implement beautiful (efficient, simple, readable) code
6. Try to find edge cases
```

[5 Problem Solving Tips for Cracking Coding Interview Questions](https://www.youtube.com/watch?v=GBuHSRDGZBY)

#### Fundamentals and General Technical 'Trivia'
> I have found technical trivia sometimes thrown into behavioral interviews; these are some of them.

What is an **Object** and a **Class**, what's the difference between them?  
- A **class** is a template for objects. A class defines object properties and behaviors, including a valid range of values, and a default value  
- An **object** is a member or an "instance" of a class. An object has a state in which all of its properties have values that you either explicitly define or that are defined by default  

What are the pillars of **OOP?**
- **Abstraction**- ability to hide things
- **Encapsulation**- binding data and functions for protection
- **Inheritance**- inheriting features of parent class
- **Polymorphism**- the ability to redefine methods for derived classes

What is method **overloading** and **overriding**?  
**Overloading:** when two or more methods in the same class share a name, but not parameters  
**Overriding:** When name and parameters of method are the same  

What is the difference between a method and a function?
 - A **function** is a set of instructions or procedures to perform a specific task.
 - A **method** is a set of instruction associated with an object and is continaed within a class.

**Recursion:**
- A function which calls itself recursively
- Consists of a base case (stopper) and a recursive case(recurser)

What's the difference between a **stack** and a **queue**?  
- Stacks "pop" data off the stack, using last-in first out (LIFO) (ex: books/pancakes)
- Queues use first-in, first-out (FIFO) (think of a pipe)
  
What is the [call stack](https://en.wikipedia.org/wiki/Call_stack)? also look into: [Memory Management](https://en.wikipedia.org/wiki/Memory_management#DYNAMIC)
  
Can you explain **dynamic vs static typing and strong vs weak typing?**  
**Static** - Data Types are checked before execution.  
**Dynamic** - Data Types are checked during execution.  
In a **strongly-typed** language, such as Python, "1" + 2 will result in a type error since these languages don't allow for "type-coercion" (implicit conversion of data types). On the other hand, a **weakly-typed language**, such as Javascript, will simply output "12" as result.  
  
Can you explain declarative vs imperative programming?
  
**Compiled vs interpreted?**  
An **Interpreted language** executes its statements line by line. Languages such as Python, Javascript, R, PHP, and Ruby are prime examples of Interpreted languages. Programs written in an interpreted language runs directly from the source code, with no intermediary compilation step.
  
:stethoscope: What do you look for when reviewing code?
- **B** ottlenecks
- **U** nnecessary work
- **D** uplicated work
  
[What is the difference between divide and conquer and dynamic programming?](https://stackoverflow.com/questions/13538459/difference-between-divide-and-conquer-algo-and-dynamic-programming)  

------------
## Data Structures and Algorithms

> :star: This is likely the **most important** section for a technical interview. Mastering your data structures and algorithms will help you solve any problem thrown at you. It may help to implement each, but understanding how each will help you solve a problem is the most important factor.  
> I have sorted these based on their frequency/utility in technical interviews.

- **Big O Notation:** :point_left: super important  
:timer_clock: Big O notation is the language we use to describe the efficiency of algorithms (time and space complexity) as an asymptotic upper bound—typically describing the worst-case scenario unless stated otherwise (e.g., average or amortized). 
For example, QuickSort runs in O(n log n) on average, but hits its O(n^2) worst case on an already-sorted array when using a naive first/last pivot (whereas Insertion Sort runs in O(n) on an already-sorted array). Big O roughly describes how operations scale with input size, dropping constants and non-dominant terms.
	* [Coding-interview university](https://github.com/jwasham/coding-interview-university#algorithmic-complexity--big-o--asymptotic-analysis)
	* [Big O cheat sheet](https://www.bigocheatsheet.com/)
	* [Python Time Complexity](https://wiki.python.org/moin/TimeComplexity)
	* [Top Coder Computational Complexity](https://www.topcoder.com/thrive/articles/Computational%20Complexity%20part%20one)
----------
- [Arrays/Lists/Strings:](https://leetcode.com/tag/array/)
	- [Two Pointers](https://leetcode.com/tag/two-pointers):
	- Sliding Window:
	- [Hashing/Dictionaries](https://leetcode.com/tag/hash-table):
		- A hash table is a data structure that maps keys to values for highly efficient lookup
- [Recursion:](https://en.wikipedia.org/wiki/Recursion_(computer_science)) 
Recursive solutions (mentioned above) are good for writing simple code, but can be very space inefficient. They can all be implemented iteratively.
	- Know how to efficiently solve Fibbonacci
- [BFS](https://leetcode.com/tag/breadth-first-search) and [DFS](https://leetcode.com/tag/depth-first-search): 
	- [Difference between bfs and dfs](https://www.geeksforgeeks.org/difference-between-bfs-and-dfs/)
- [Trees :deciduous_tree:](https://leetcode.com/tag/tree): 
	- Note: learn binary tree traversal
- [Linked lists](https://leetcode.com/tag/linked-list): 
A linked list is a data structure that represents a sequence of nodes. A singly [linked list](https://www.tutorialspoint.com/python_data_structure/python_linked_lists.htm) is a sequence of data elements, which are connected together via links (pointers). A doubly linked list gives each node pointers to both the next node and the previous node.
	- [Leetcode Linkedlist lesson](https://leetcode.com/explore/learn/card/linked-list/)
- [Stacks](https://leetcode.com/tag/stack) :pancakes:: Last in first out (LIFO)
- [Heaps / Priority Queues](https://leetcode.com/tag/heap-priority-queue): Queues(FIFO), [pydocs heapq](https://docs.python.org/3/library/heapq.html)
-----
- [Binary Search](https://leetcode.com/tag/binary-search): 
	- [Binary search Leetcode article](https://leetcode.com/discuss/general-discussion/786126/python-powerful-ultimate-binary-search-template-solved-many-problems): binary search is more useful than you think :zap:
- [Divide and Conquer](https://leetcode.com/tag/divide-and-conquer):
Divide and Conquer works by dividing the problem into sub-problems, conquer each sub-problem recursively and combine these solutions. Dynamic programming is its extension.
- [Dynamic Programming](https://leetcode.com/tag/dynamic-programming): 
Dynamic programming is mostly the process of finding overlapping subproblems and caching results for later(memoization). (ie solving recursive problems iteratively and/or with caching)
	* [Errichto Dynamic Programming Lecture 1](https://www.youtube.com/watch?v=YBSt1jYwVfU&list=PLIin1ELTMmjYRmbQo_fYwU2vWtaK5CXxp&index=1)     
	* [5 Simple Steps for Solving Dynamic Programming Problems](https://www.youtube.com/watch?v=aPQY__2H3tE)
	* [Unique paths](https://www.youtube.com/watch?v=fEcyKrdIkho): my favorite DP problem
- [Greedy Algorithms](https://leetcode.com/tag/greedy): 
Chooses the closest optimum is chose at each step to achieve the best solution.
- [Backtracking](https://leetcode.com/tag/backtracking): 
Backtracking is a technique that considers searching every possible combination for solving a computational problem. It is known for solving problems recursively one step at a time; if its not on the right 'path' it backtracks. Backtracking is a refined brute force approach which is generally used when there are possibilities of multiple solutions.
	- [Backtracking with examples and generic solver](https://cs.lmu.edu/~ray/notes/backtracking/)
	- https://www.interviewbit.com/courses/programming/topics/backtracking/
	- https://www.hackerearth.com/practice/basic-programming/recursion/recursion-and-backtracking/tutorial/
- [Union Find](https://leetcode.com/tag/union-find): 
	- [Union Find in 5 minutes](https://www.youtube.com/watch?v=ayW5B2W9hfo)
- [Graphing](https://leetcode.com/tag/graph):
- [Sorting Algorithms](https://leetcode.com/tag/sorting): (Quick, Merge, Selection, Tim)  
You aren't likely to be asked to implement these, but knowledge of their runtimes is useful
- [Bit Manipulation](https://leetcode.com/tag/bit-manipulation): CTCI places these in high importance, but I do not think they are asked that often
	- [Bits Cheat Sheet](https://github.com/jwasham/coding-interview-university/blob/main/extras/cheat%20sheets/bits-cheat-sheet.pdf)
	
----  
- [SQL](https://leetcode.com/tag/database/):  
Interviewing for data science and data analytics roles, I have found sql questions thrown in. They will tell you if its in the interview.
	- [Mode (SQL)](https://www.thoughtspot.com/sql-tutorial), [strataScratch](https://www.stratascratch.com/)

---------------------------------

## Programming Languages :scroll:
Moved to its own guide: **[Programming Languages README](programming-languages/README.md)** (Python, JavaScript, Java, C, C++, Scala, Go, Rust, Bash).

-----------------

<h1 align='center'>Tools</h1><br>

----------------

## Git

<img align="right" width="50" height="50" src="https://git-scm.com/images/logos/downloads/Git-Icon-1788C.png">

> Git is an additive version control system used to aid cooperation on projects. It is usually used in conjunction with [Github](https://github.com/). Git and Github are almost ubiquitiously used by tech companies and is extremely useful to learn. Github is a great place to host your portfolio and demonstrate your knowledge.    

 <img align="right" height="230" src="https://tutorialslink.com/Article_img/Blog_image/a0f60344-2db5-4f1c-bde7-2abd7fe8b96c.png">

[:open_book: Git book](https://git-scm.com/book/en/v2): a really helpful website  

**Guides to contributing to open source:**  
[Contributing to your first open source project](https://github.com/firstcontributions/first-contributions)  
[Blog how to make your first contribution](https://dev.to/codesandboxio/how-to-make-your-first-open-source-contribution-2oim)   
[Hacktoberfest :jack_o_lantern:](https://github.blog/2021-10-07-githubs-guide-hacktoberfest-2021/)  
[Scikitlearn contribution guide](https://scikit-learn.org/dev/developers/contributing.html#contributing-code)  
[How to write a good commit message](https://chris.beams.io/posts/git-commit/) :heart_eyes:  

**Markdown help:** :octocat: 
> [Markdown Cheatsheet (general)](https://wordpress.com/support/markdown-quick-reference/)  
> [Mastering markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)  
> [List of great github profile readmes](https://github.com/codeSTACKr/awesome-github-profile-readme)  
> [List of github  actions repos](https://github.com/sdras/awesome-actions)  
> [Emoji Cheatsheet](https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md#objects) :heart_eyes:  
> [Simple Icons](https://simpleicons.org)  
> [Shield Badge Creator](https://shields.io) :shield: 
  
**Helpful Videos:**
- [100 second git summary (video)](https://www.youtube.com/watch?v=hwP7WQkmECE)
- [Learn git in 15 min (video)](https://www.youtube.com/watch?v=USjZcfj8yxE&list=PLIin1ELTMmjYRmbQo_fYwU2vWtaK5CXxp&index=1)

My general initial local project workflow:
```bash
git init
git switch -c <branch-name>
git add <files>
git status
git commit -m "Describe your change concisely"
git fetch origin main
git push -u origin <branch-name>
```

## Docker
> :whale: [Docker](https://docs.docker.com/get-started/docker-overview/) is an open platform for developing, shipping, and running applications. Docker provides the ability to package and run an application in a loosely isolated environment called a container.  

**Docker architecture**  
*Docker uses a client-server architecture.* The Docker client talks to the Docker daemon, which does the heavy lifting of building, running, and distributing your Docker containers. The Docker client and daemon can run on the same system, or you can connect a Docker client to a remote Docker daemon. The Docker client and daemon communicate using a REST API, over UNIX sockets or a network interface. Another Docker client is Docker Compose, which lets you work with applications consisting of a set of containers.

**The Docker daemon**  
The Docker daemon (dockerd) listens for Docker API requests and manages Docker objects such as images, containers, networks, and volumes. A daemon can also communicate with other daemons to manage Docker services.

**The Docker client**  
The Docker client (docker) is the primary way that many Docker users interact with Docker. When you use commands such as docker run, the client sends these commands to dockerd, which carries them out. The docker command uses the Docker API. The Docker client can communicate with more than one daemon.

**Docker registries**  
*A Docker registry stores Docker images.* Docker Hub is a public registry that anyone can use, and Docker is configured to look for images on Docker Hub by default. You can even run your own private registry.

When you use the docker pull or docker run commands, the required images are pulled from your configured registry. When you use the docker push command, your image is pushed to your configured registry.

**Docker objects**  
When you use Docker, you are creating and using images, containers, networks, volumes, plugins, and other objects.

**Images**  
*An image is a read-only template with instructions for creating a Docker container.* Often, an image is based on another image, with some additional customization. For example, you may build an image which is based on the ubuntu image, but installs the Apache web server and your application, as well as the configuration details needed to make your application run.

You might create your own images or you might only use those created by others and published in a registry. To build your own image, you create a Dockerfile with a simple syntax for defining the steps needed to create the image and run it. Each instruction in a Dockerfile creates a layer in the image. When you change the Dockerfile and rebuild the image, only those layers which have changed are rebuilt. This is part of what makes images so lightweight, small, and fast, when compared to other virtualization technologies.

**Containers**  
*A container is a runnable instance of an image.* You can create, start, stop, move, or delete a container using the Docker API or CLI. You can connect a container to one or more networks, attach storage to it, or even create a new image based on its current state.

By default, a container is relatively well isolated from other containers and its host machine. You can control how isolated a container’s network, storage, or other underlying subsystems are from other containers or from the host machine.

A container is defined by its image as well as any configuration options you provide to it when you create or start it. When a container is removed, any changes to its state that are not stored in persistent storage disappear.

**Docker Swarm:** emphasizes ease of use, making it most suitable for simple applications that are quick to deploy and easy to manage. Manages multiple containers.
 
------
[Kubernetes](https://kubernetes.io/) is an open-source system for automating deployment, scaling, and management of containerized applications. Manages multiple containers
  
[Kubernetes vs Docker Swarm](https://www.bmc.com/blogs/kubernetes-vs-docker-swarm/)

------------------

## Node js

<img align="right" width="50" src="https://upload.wikimedia.org/wikipedia/commons/d/d9/Node.js_logo.svg">

> A backend JavaScript runtime environment which can execute javaScript outside of a web browser. Node lets you use command line tools and for server-side scripting where dynamic web page content is produced before the page is sent to the user’s browser.

Here is how PHP or ASP handles a file request:
1. Sends the task to the computer's file system.
2. Waits while the file system opens and reads the file.
3. Returns the content to the client.
4. Ready to handle the next request.

Here is how Node.js handles a file request:
1. Sends the task to the computer's file system.
2. Ready to handle the next request.
3. When the file system has opened and read the file, the server returns the content to the client.  
Node.js eliminates the waiting, and simply continues with the next request.

Node.js runs single-threaded, non-blocking, asynchronous programming, which is very memory efficient.
- Node.js can generate dynamic page content
- Node.js can create, open, read, write, delete, and close files on the server
- Node.js can collect form data
- Node.js can add, delete, modify data in your database

[Node interview repo](https://elemefe.github.io/node-interview/#/sections/en-us/?id=guide)  
[Node interview questions](https://www.interviewbit.com/node-js-interview-questions/)

## React
[:atom: React.js](https://react.dev/) is JavaScript Library for building user interfaces

[React interview questions](https://www.interviewbit.com/react-interview-questions/)

-----------------------

## Databases
Moved to its own guide: **[Databases README](databases/README.md)** (SQL & NoSQL, DBMS, DDL/DML/DCL/TCL, relational modeling, normalization, transactions, indexing/B-Trees, and ETL).

----------------------------

## CI and CD
> :rocket: CI and CD are two acronyms frequently used in modern development practices and DevOps. CI stands for continuous integration, a fundamental DevOps best practice where developers frequently merge code changes into a central repository where automated builds and tests run. But CD can either mean continuous delivery or continuous deployment. 

[Redhat what is ci/cd](https://www.redhat.com/en/topics/devops/what-is-ci-cd)  
[Atlassian ci vs cd](https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment)
![cicd](https://wac-cdn.atlassian.com/dam/jcr:b2a6d1a7-1a60-4c77-aa30-f3eb675d6ad6/ci%20cd%20asset%20updates%20.007.png?cdnVersion=1849)  

[Jenkins](https://www.jenkins.io/)  

[Link to top](#table-of-contents) :point_left:

--------------------

## API Design:

**RESTful API**:
- An architectural style for an application program interface (API) that uses HTTP requests to access and use data. That data can be used to GET, PUT, POST and DELETE data types, which refers to the reading, updating, creating and deleting of operations concerning resources.

REST = REpresentational State Transfer

**CRUD** : for persistent data
- Create = post
- Read = get
- Update = put
- Delete = delete
  
  
- GET to retrieve a resource;
- PUT to change the state of or update a resource, which can be an object, file or block;
- POST to create that resource; and
- DELETE to remove it.

**Persistence** is said to be ["orthogonal"](https://en.wikipedia.org/wiki/Orthogonality#Computer_science) or "transparent" when it is implemented as an intrinsic property of the execution environment of a program. An orthogonal persistence environment does not require any specific actions by programs running in it to retrieve or save their state.

**Non-orthogonal** persistence requires data to be written and read to and from storage using specific instructions in a program, resulting in the use of persist as a transitive verb: On completion, the program persists the data.
The advantage of orthogonal persistence environments is simpler and less error-prone programs

**SOAP** (formerly an acronym for Simple Object Access Protocol) is a messaging protocol specification for exchanging structured information in the implementation of web services in computer networks. It uses XML Information Set for its message format, and relies on application layer protocols, most often Hypertext Transfer Protocol (HTTP)  

**GraphQL:**
- A query/manipulation language for your API and a runtime for fulfilling queries with existing data
- https://graphql.guide/

**OLTP vs OLAP** 
- [link](https://techdifferences.com/difference-between-oltp-and-olap.html#:~:text=OLTP%20and%20OLAP%20both%20are,is%20an%20analytical%20processing%20system.&text=The%20basic%20difference%20between%20OLTP,online%20database%20query%20answering%20system.)
- Both are online processing systems. OLTP is a transactional processing sys which modifies data while OLAP is an analytical processing system which queries.

------------------------------------------------------

## HTTP 
**(Hypertext Transfer Protocol)**

([HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)) is an [application-layer](https://en.wikipedia.org/wiki/Application_Layer) protocol for transmitting hypermedia documents, such as HTML. It was designed for communication between web browsers and web servers, but it can also be used for other purposes. HTTP follows a classical [client-server model](https://en.wikipedia.org/wiki/Client%E2%80%93server_model), with a client opening a connection to make a request, then waiting until it receives a response. HTTP is a [stateless protocol](https://en.wikipedia.org/wiki/Stateless_protocol), meaning that the server does not keep any data (state) between two requests. Though often based on a TCP/IP layer, it can be used on any reliable [transport layer](https://en.wikipedia.org/wiki/Transport_Layer), that is, a protocol that doesn't lose messages silently like UDP does. RUDP — the reliable update of UDP — is a suitable alternative.

<img align="right" height="250" src="https://mdn.github.io/shared-assets/images/diagrams/http/overview/http-layers.svg">

[Http overview](https://www.tutorialspoint.com/http/http_overview.htm)
 
Caching: https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching
 
**Cookies:** :cookie:
- a small piece of data that a server sends to the user's web browser. The browser may store it and send it back with later requests to the same server. Typically, it's used to tell if two requests came from the same browser — keeping a user logged-in, for example. It remembers stateful information for the stateless HTTP protocol.
 
**Cookies** are mainly used for three purposes:
- **Session management**
	- Logins, shopping carts, game scores, or anything else the server should remember
- **Personalization**
	- User preferences, themes, and other settings
- **Tracking**
	- Recording and analyzing user behavior

[How a browser works](https://web.dev/articles/howbrowserswork)

## HTTP request methods (HTTP verbs):

Indicate the desired action to be performed for a given resource. Each of them implements a different semantic, but some common features are shared by a group of them: e.g. a request method can be [safe](https://developer.mozilla.org/en-US/docs/Glossary/Safe), [idempotent](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent), or [cacheable](https://developer.mozilla.org/en-US/docs/Glossary/Cacheable).

- GET
	- The GET method requests a representation of the specified resource. Requests using GET should only retrieve data.
- HEAD
	- The HEAD method asks for a response identical to that of a GET request, but without the response body.
- POST
	- The POST method is used to submit an entity to the specified resource, often causing a change in state or side effects on the server.
- PUT
	- The PUT method replaces all current representations of the target resource with the request payload.
- DELETE
	- The DELETE method deletes the specified resource.
- CONNECT
	- The CONNECT method establishes a tunnel to the server identified by the target resource.
- OPTIONS
	- The OPTIONS method is used to describe the communication options for the target resource.
- TRACE
	- The TRACE method performs a message loop-back test along the path to the target resource.
- PATCH
	- The PATCH method is used to apply partial modifications to a resource.

**WebSockets:**
- Provide a persistent connection between a client and server that both parties can use to start sending data at any time.  
https://blog.teamtreehouse.com/an-introduction-to-websockets

The client establishes a WebSocket connection through a process known as the WebSocket handshake. This process starts with the client sending a regular HTTP request to the server. An Upgrade header is included in this request that informs the server that the client wishes to establish a WebSocket connection.

Here is a simplified example of the initial request headers.
> - GET ws://websocket.example.com/ HTTP/1.1
> - Origin: http://example.com
> - Connection: Upgrade
> - Host: websocket.example.com
> - Upgrade: websocket

## TCP/IP

## Model View Controller (MVC)
<img align="right" height="230" src="https://developer.mozilla.org/en-US/docs/Glossary/MVC/model-view-controller-light-blue.png">

- Model
	- The central component of the pattern. It is the application's dynamic data structure, independent of the user interface. It directly manages the data, logic and rules of the application. It receives user input from the controller.
- View
	- Any representation of information such as a chart, diagram or table.
- Controller
	- Accepts input and converts it to commands for the model or view  

------------------------------------------------------
## AWS

<img align="right" width="90" src="https://upload.wikimedia.org/wikipedia/commons/9/93/Amazon_Web_Services_Logo.svg">

### Amazon Web Services / Cloud Data Principles

> :cloud: I took the [AWS cloud practioner ceritification](https://aws.amazon.com/certification/certified-cloud-practitioner/) and [passed](https://www.linkedin.com/feed/update/urn%3Ali%3Aactivity%3A6847536534841802752) after two days of studying mainly using resources provided by AWS. This is the easiest AWS certification, but there are a lot of general pieces of knowledge needed to pass it.

**What the Cloud is:** servers that are accessed over the internet, and the software and databases that run on those servers.  

**Serverless:** an AWS architectural design principle based, where developers focus on the applications that they want to put into AWS resources, and serverless solutions such as AWS Lambda will then interpret the application and provision the compute and storage power required for execution.

**Virtual Private Cloud (VPC):**
a plot of virtual space within the Amazon Cloud to work within. A user or account may have many VPCs, but must have at least one VPC to act as a designated workspace to house your AWS cloud resources. VPC is a backbone principle of AWS cloud architecture, and they can connect to one another to create private and public networks.  
VPC has 4 main subcomponents 
- SUBNET: a network inside an IP network. 
- INTERNET GATEWAY: connection between your VPC and the internet
- ROUTE TABLE: contains a set of rules, called routes, that are used to determine where network traffic from your subnet or gateway is directed.
- NETWORK ACCESS CONTROL LIST (NACL)

**Elastic Compute Cloud (EC2):** a scalable computing capacity or virtual machine (VM) powered by AWS. A backbone resource of AWS that supports application hosting, remote network logins and gateways, database hosting and more.

**Simple Storage Service (S3):** has a simple web services interface that you can use to store and retrieve any amount of data, at any time, from anywhere on the web. This data is stored in buckets, and you pay as you go for the size of storage you need. S3 is not able to be queried like a database and is not designed for frequent or mass request access. S3 buckets can be used to house the files such as HTML, JS, and CSS for a static web site, and then host that static website.

**Relational Database Service (RDS):** RDS makes it easy to set up, operate, and scale a relational database in the cloud. It provides cost-efficient and resizable capacity while automating time-consuming administration tasks such as hardware provisioning, database setup, patching and backups. It frees you to focus on your applications so you can give them the fast performance, high availability, security and compatibility they need. Amazon RDS is available on several database instance types - optimized for memory, performance or I/O - and provides you with six database engines to choose from, including Aurora, PostgreSQL, MySQL, MariaDB, Oracle Database, and SQL Server.

**Elastic Block Store (EBS):** is a block-storage service designed for use with Amazon Elastic Compute Cloud (EC2) for both throughput and transaction intensive workloads at scale. A broad range of workloads, such as relational and non-relational databases, enterprise applications, containerized applications, big data analytics engines, file systems, and media workflows are deployed on Amazon EBS. You may only mount one EC2 to an EBS at a time. Designed for mission-critical systems, EBS volumes are replicated within an Availability Zone (AZ) and can easily scale to petabytes of data. Also, you can use EBS Snapshots with automated lifecycle policies to back up your volumes in S3, while ensuring geographic protection of your data and business continuity.

**Elastic File System (EFS):** a network file system (NFS), that is scalable and fully managed by AWS. Amazon EFS is designed to provide massively parallel shared access to thousands of Amazon EC2 instances. Customers can use EFS to lift-and-shift existing enterprise applications to the AWS Cloud. Other use cases: big data analytics, web serving and content management, application development and testing, media workflows, database backups, and container storage. EFS is a regional service storing data within and across multiple (AZs) for high availability and durability. Amazon EC2 instances can access your file system across AZs, regions, and VPCs, while on-premises servers can access using AWS Direct Connect or AWS VPN. Not supported for Windows EC2 Instances.

**FSx:** see above EFS. Comparable to EFS but built on Windows Server and supports Windows EC2, Linux, and MacOS Compute Instances.

**Identity and Access Management (IAM):** AWS Identity and Access Management (IAM) enables you to manage access to AWS services and resources securely. Using IAM, you can create and manage AWS users and groups, and use permissions.

**AWS Lambda:** is a serverless compute service that lets you run code without provisioning ormanaging servers, creating workload-aware cluster scaling logic, maintaining event integrations, or managing runtimes. Just upload your code as a ZIP file or container image, and Lambda allocates compute execution power and runs your code based on the incoming request or event. You can set up your code to automatically trigger from 140 AWS services or call it directly. You can write Lambda functions in any language and use both serverless and container tools, such as AWS SAM or Docker CLI, to build, test, and deploy your Functions.

**Amazon SageMaker:** is a fully-managed service that enables data scientists and developers to quickly build, train, and deploy machine learning models at any scale.  

NACL |Security Group
------------ | -------------
NACL can be understood as the firewall for the subnet | Security group can be understood as a firewall to protect EC2 instances
Stateless, meaning any change applied to an incoming rule isn’t automatically applied to an outgoing rule | Stateful, any changes which are applied to an incoming rule is automatically applied to an outgoing rule

What are the different types of EC2 instances?  
There 5 different types of EC2 instances: general purpose, compute-optimized, memory-optimized, storage-optimized, accelerated computing. Know each.

**IaaS:** Infastructure as a Service -using virtual resources  
**PaaS:** Platform as a Service -a platform for an end user to manage applications  
**SaaS:** Software as a Service -on demand software  
**FaaS:** Function as a Service -manage functions  
**DaaS:** Data as a Service  

What are the **6 pillars** of the AWS Well-Architected Framework?  
- Operational Excellence
- Security
- Reliability
- Performance Efficiency
- Cost Optimization
- Sustainability
  
Can you explain the concept of serverless?

----------------------------

## Software Testing:
:hammer_and_wrench: There are many approaches available in [software testing](https://en.wikipedia.org/wiki/Software_testing). Reviews, walkthroughs, or inspections are referred to as static testing(verification), whereas executing programmed code with a given set of test cases is referred to as [dynamic testing](https://en.wikipedia.org/wiki/Dynamic_testing)(validation)

Automation Testing: Selenium and Katalon Studio

### White Box Testing:
an internal perspective of the system, as well as programming skills, are used to design test cases. This testing is usually done at the unit level.
- [API testing](https://en.wikipedia.org/wiki/API_testing): testing of the application using public and private APIs (application programming interfaces)
- [Code coverage](https://en.wikipedia.org/wiki/Code_coverage): creating tests to satisfy some criteria of code coverage (e.g., the test designer can create tests to cause all statements in the program to be executed at least once)
- [Fault injection methods](https://en.wikipedia.org/wiki/Fault_injection): intentionally introducing faults to gauge the efficacy of testing strategies
- [Mutation testing methods](https://en.wikipedia.org/wiki/Mutation_testing)
- [Static testing methods](https://en.wikipedia.org/wiki/Static_testing)

### Black Box Testing:
testing method in which testers evaluate the functionality of the software under test without looking at the internal code structure.
- Black-box testing methods include: equivalence partitioning, boundary value analysis, all-pairs testing, state transition tables, decision table testing, fuzz testing, model-based testing, use case testing, exploratory testing, and specification-based testing.
It can be applied to all levels of software testing, usually used at higher levels.

### Grey Box Testing:
involves having knowledge of internal data structures and algorithms for purposes of designing tests while executing those tests at the user, or black-box level.

## Testing Levels: 
**1. Unit Testing**
	- Unit testing refers to tests that verify the functionality of a specific section of code, usually at the function level. In an object-oriented environment, this is usually at the class level, and the minimal unit tests include the constructors and destructors. 
	- Unit testing might include static code analysis, data-flow analysis, metrics analysis, peer code reviews, code coverage analysis and other software testing practices.

**2. Integration Testing:**  
	Integration Testing is the process of testing the connectivity or data transfer between a couple of unit tested modules.
	
**3. System Testing:**  
	A completely integrated system to verify that the system meets its requirements. For example, a system test might involve testing a login interface, then creating and editing an entry, plus sending or printing results, followed by summary processing or deletion (or archiving) of entries, then logoff.

**4. Acceptance Testing:**  
	Operational readiness of the system to be supported and integrated. Final Step to see if it doesn’t break anything else.

## Testing types, techniques and tactics:

**Installation testing:** self explanatory

**Compatibility testing:** Testing compatibility with other applications or OS or versions.
	
**Smoke** and **Sanity** testing: 
- Sanity testing determines whether or not to test further
- Smoke testing consists of minimal attempts to operate the software

**Regression testing:** Method for finding defects after a major code change. To find regressions (degraded or lost features). 

**Acceptance testing:** A smoke test or acceptance testing by the customer.

**Alpha/beta testing:** user acceptance testing by the customer/ testers

**Functional** vs **non-functional** testing: test if it fits specifications vs performance and scalability

**Continuous testing:** using automated tests as part of the delivery pipeline

**Destructive testing:** attempts to cause the software to fail

Talk to me about which debuggers/testing software you have used in order to fix programming errors?  

Test Driven Development: (develop tests before coding)
- [Cypress](https://www.cypress.io/)
- [Jest](https://jestjs.io/)
- [Test Driven Development (video)](https://www.youtube.com/watch?v=Jv2uxzhPFl4&list=PLIin1ELTMmjYRmbQo_fYwU2vWtaK5CXxp&index=1)

------------------------------------------------

## Parallel Processing:
> Multiple processes done in separate memory locations

Both processes and threads are independent sequences of execution. The typical difference is that threads (of the same process) run in a shared memory space, while processes run in separate memory spaces.
- A [Fork](https://en.wikipedia.org/wiki/Fork_(system_call)) is when a process creates a copy of itself.

### Process
Each [process](https://en.wikipedia.org/wiki/Process_(computing)) provides the resources needed to execute a program. A process has a virtual address space, executable code, open handles to system objects, a security context, a unique process identifier, environment variables, a priority class, minimum and maximum working set sizes, and at least one thread of execution. Each process is started with a single thread, often called the primary thread, but can create additional threads from any of its threads.

### Thread 
:thread: A thread is an entity within a process that can be scheduled for execution. All threads of a process share its virtual address space and system resources. In addition, each thread maintains exception handlers, a scheduling priority, thread local storage, a unique thread identifier, and a set of structures the system will use to save the thread context until it is scheduled. The thread context includes the thread's set of machine registers, the kernel stack, a thread environment block, and a user stack in the address space of the thread's process. Threads can also have their own security context, which can be used for impersonating clients.
  
Concurrency: https://en.wikipedia.org/wiki/Concurrency_(computer_science)
  
Daemon: https://en.wikipedia.org/wiki/Daemon_(computing)

### ASYNC Await
- Async makes a function return a Promise
- Await makes a function wait for a Promise
Fake synchronous checks if we are not breaking the execution thread

A **Promise** is a proxy for a value not necessarily known when the promise is created. It allows you to associate handlers with an asynchronous action's eventual success value or failure reason. This lets asynchronous methods return values like synchronous methods: instead of immediately returning the final value, the asynchronous method returns a promise to supply the value at some point in the future.

A **Promise** is in one of these states:
- Pending: initial state, neither fulfilled nor rejected.
- Fulfilled: meaning that the operation was completed successfully.
- Rejected: meaning that the operation failed.

Consider the standard producer-consumer problem. Assume, we have a buffer of 4096-byte length. A producer thread collects the data and writes it to the buffer. A consumer thread processes the collected data from the buffer. The objective is, both the threads should not run at the same time. 

A [**mutex**](https://en.wikipedia.org/wiki/Mutual_exclusion) is a locking mechanism used to synchronize access to a resource. Only one task (can be a thread or process based on OS abstraction) can acquire the mutex. It means there is ownership associated with a mutex, and only the owner can release the lock (mutex). 

Using **Mutex**: 
- A **mutex** provides mutual exclusion, either producer or consumer can have the key (mutex) and proceed with their work. As long as the buffer is filled by the producer, the consumer needs to wait, and vice versa. 
- At any point of time, only one thread can work with the entire buffer. The concept can be generalized using **semaphore**. 

:crossed_flags: **Semaphore** is a signaling mechanism (“I am done, you can carry on” kind of signal). For example, if you are listening to songs (assume it as one task) on your mobile phone and at the same time, your friend calls you, an interrupt is triggered upon which an interrupt service routine (ISR) signals the call processing task to wake up. 
  
Using **Semaphore**:
- A **semaphore** is a generalized mutex. In lieu of a single buffer, we can split the 4 KB buffer into four 1 KB buffers (identical resources). A semaphore can be associated with these four buffers. The consumer and producer can work on different buffers at the same time.

-----------------------------------------------------

## System Design preparation:

> :building_construction: This section is more of a high level view of some important things to know about database design and software design. You may get a more in depth system design focused interview where you are asked to design a product or fix/improve one.  
[Here is a useful repo for a system design interview](https://github.com/donnemartin/system-design-primer)

![system design overview](https://i.imgur.com/jj3A5N8.png)

### ACID :alembic:
- Atomicity - each transaction is a single unit (fails or succeeds completely)
- Consistency - a transaction can only bring the database from one valid state to another
- Isolation - concurrent transactions execute independently without interfering with each other (preventing anomalies like dirty, non-repeatable, or phantom reads, depending on the isolation level)
- Durability - once a transaction has been committed it will remain so

### CAP Theorem for distributed computing
this states that it is not possible for a distributed computer system to simultaneously provide all three of the following guarantees:
- **Consistency** (all nodes see the same data even at the same time with concurrent updates )
- **Availability** (a guarantee that every request receives a response about whether it was successful or failed)
- **Partition tolerance** (the system continues to operate despite arbitrary message loss or failure of part of the system)

### Code Reusability
Candidate design features for software reuse include:
- [Adaptable](https://en.wikipedia.org/wiki/Adaptability)
- Brief: small size
- [Consistency](https://en.wikipedia.org/wiki/Consistency)
- [Correctness](https://en.wikipedia.org/wiki/Correctness_(computer_science))
- [Extensibility](https://en.wikipedia.org/wiki/Extensibility)
- Fast
- Flexible
- Generic
- Localization of volatile (changeable) design assumptions (David Parnas)
- [Modularity](https://en.wikipedia.org/wiki/Modularity_(programming))
- [Orthogonality](https://en.wikipedia.org/wiki/Orthogonality)
- Parameterization
- Simple: low complexity
- Stability under changing requirements

## SOLID
> Five design principles intended to make software designs more understandable, flexible, and maintainable

### Single Responsibility Principle (SRP)
This principle states that there should never be more than one reason for a class to change. This means that you should design your classes in such a way that each class should have a single purpose.
- Ex: An Account class is responsible for managing Current and Saving Account but a CurAccount and a SavingAccount classes are specialized. Hence both are responsible for a single purpose only.

### Open/Closed Principle (OCP)
This principle states that software entities **(classes, modules, functions, etc.) should be open for extension but closed for modification.** The "closed" part of the rule states that once a module has been developed and tested, the code should only be changed to correct bugs. The "open" part says that you should be able to extend existing code in order to introduce new functionality.
- Ex: A PaymentGateway base class contains all basic payment related properties and methods. This class can be extended by different PaymentGateway classes for different payment gateway vendors to achieve their functionalities. Hence it is open for extension but closed for modification.

### Liskov Substitution Principle (LSP)
This principle states that functions that use pointers or references to base classes must be able to use objects of derived classes without knowing it.
- Ex: Assume that you have an inheritance hierarchy with Person and Student. Wherever you can use Person, you should also be able to use a Student, because Student is a subclass of Person.

### Interface Segregation Principle (ISP)
This principle states that Clients should not be forced to depend upon interfaces that they don’t use. This means the number of members in the interface that is visible to the dependent class should be minimized.

### Dependency Inversion Principle (DIP)
- High level modules should not depend upon low level modules. Both should depend upon abstractions.
- Abstractions should not depend upon details. Details should depend upon abstractions.
- It helps us to develop loosely coupled code by ensuring that high-level modules depend on abstractions rather than concrete implementations of lower-level modules. The Dependency Injection pattern is an implementation of this principle

### DRY (Don’t Repeat Yourself)
This principle states that each small piece of knowledge (code) may only occur exactly once in the entire system. This helps us to write scalable, maintainable and reusable code.

-------------------------------------------
[Link to top](#table-of-contents) :point_left:

## Data, Statistics & Probability :bar_chart:
Moved to its own guide: **[Data, Statistics & Probability README](data-and-stats/README.md)** (probability, distributions, analysis types, hypothesis & A/B testing, data cleaning, and Spark).

---------------------------------------------

## ML Prep & NLP :brain:
Moved to its own guide: **[ML Prep & NLP README](ml-prep/README.md)** (evaluation metrics, supervised & unsupervised algorithms, bias–variance, regularization, deep learning, and NLP).

[Link to top](#table-of-contents)

===========================================================
<img src="https://media.giphy.com/media/VgCDAzcKvsR6OM0uWg/giphy.gif" width="50">

## TODO
- add spark and kafka and hadoop section
- add messaging services section ie Redis, Kafka, RabbitMQ, SQS
