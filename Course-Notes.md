These are the course notes for _Technical Writing: How to Write Software Documentation_

# Section 1 - Getting Started with Technical Writing

## Similar job titles
* Technical Writer
* Technical Communicator
* Information Architect
* Business Analyst
* Support Specialist
* Information Developer

## Two types of documentation:
1. Functional
	- Describe what you see in front of you
	- What does it do?
	- Usually for physical products 
	- Not used for software docs too much - good UX design is better for that
2. Task Oriented
	- Instructions on how to accomplish a complicated task
	- This is what software documentation is

# Section 2 Notes
How to start the calculator application on Dan's Android phone
1. Start you mobile phone and enter your pin to login
1. Swipe upwards to view the secondary page of application icons
1. Locate the calculator icon in the upper right of the screen
1. Press this icon to start the calculator application

# Section 3 - Github/Markdown

# Section 4 - Style Guide

## Notes
* Tone of writing, branding, fonts, logos
* Write concisely
* Write in simple present https://www.grammarly.com/blog/simple-present/
* Postive formulations
* - YES - To do A, then do B
* - NO - Do not do A if you do not want B
* Describe actions in chronological order
* Use Active Voice and Present tense
* Use a spell checker!

## How to calculate the cost of a $1 sandwich and a $2 coffee
1. Start the calculator
2. Press the number "1" on the calculator display screen
3. Press the plus-sign "+" 
4. Press the number "2" on the calculator display screen
5. Now press the equals-sign "=" and these numbers will be added together and displayed on the screen

# Section 5 - Structured Writing

## Notes
* Create templates for your documentation - for structured and organized info
* You need XML in modern technical writing
* DITA (type of XML)
* Stay away from MS Word - use wiki format


## Topic Types/Information Types
- concept
- task
- reference

# Section 6 - 12 Principles of Technical Writing
1. Decide whom are you writing for (target audience)
1. Identify user information needs
1. Decide how you are going to address end user (style guide)
1. Decide which deliverables to create (different deliverables for different end users, Getting Started, Quick Start, dev docs, admin docs)
1. Decide which tools to use (each tool has strengths/weaknesses, make sure you can scale, use DITA)
1. Decide on the structure of you content (this is steered by the user experience, often software documentation is integrated right into the software itself)
1. Decide which information channel to use (HTML format to be searchable, video content, infographics, sometimes the software docs are gated)
1. Write the documentation
1. Use images and video when appropriate
1. Publish the first version (sometimes like software development you deliver a MVP)
1. Collect feedback and improve
1. Repeat

# Section 7 - DITA
## 7 Common Information Types
1. Concept
1. Procedure
1. Process
1. Principle
1. Fact
1. Structure
1. Classification
## 3 Main DITA Information Types
1. [Concept](https://github.com/danstafford/test-documentation/wiki/Information-Types#concept) - answers "What is.." questions, background info, examples
1. [Task](https://github.com/danstafford/test-documentation/wiki/Information-Types#task) - answers "How do I..?", knowledge of concept is assumed, specific singular task
1. [Reference](https://github.com/danstafford/test-documentation/wiki/Information-Types#reference) - suitable for bibliographies, catalogues, list of recipe ingredients, often displayed in a table 

## Authoring in DITA
* allows modular and reusable content
* has strict rules in writing the content
* deliverables are organized with maps outside of the topic
* write in a way where you are not expecting other content to exist (context-free)

## Information Architecture in DITA
* different levels of content reuse - deliverables, map, topic, topic element (like DRY in programming)
* micro text used to construct information
* specific linking strategies, define rules, auto-generate links
* filter and flag content based on conditions to produce tailored content or profiles
* taxonomy and metadata 

## Oxygen Notes
* DITA XML uses the _.ditamap_ extension and has topics use the _.dita_ extension. The map contains the .dita files. It is like a table of contents.

# Section 8 - Graphics in Software Documentation
## Types of Graphics
* Process graphics - go through steps, arrive at results
* Architectural graphics - shows how a system is working
* Also there are infographics - high-level overview, there are templates for these, make sure accessible, consistent styling, translation ready

There are many graphics tools, here are a few: MS PP, Google Slides, app.daigrams.net, easel.ly, canva.com

# Section 9 - Information Architecture
## Thinking Pattens
* Target Users
* Consumption Patterns
* Product Standards
* Update Cycles

## Metadata
[Dublin Core](https://www.dublincore.org/resources/metadata-basics/) is a ISO Standard for taxonomy

# Section 10 - Additional Material
Have a Standards and Guidelines outlining how to structure the content, it's styling, etc.  
## In general
* write simply
* use short sentences
* have precise and concise text
* avoid redundancies
* use visual aids

## Targeting Content for Users - Know your target user
Examples
* Administrators
* Devs
* End-users
* Consultants

Be aware of delivery channels (printed document, laptop, mobile, etc.)

## Structured Writing
* River Raft Concept
* STOP (Sequential Thematic Organization of Publications) Concept

## Why use Structured Writing?
* Organized content
* Maintainable
* Reusable
* Easily targeted to audience
* Coordinate with a team

# Section 11 - Bonus Material: Quality in Software Documentation
## 11 Aspects of quality in software documentation
1. Appropriate tone
1. Searchable
1. Helpful
1. Comprehensive
1. Useable
1. Visual
1. Readable
1. Translatable and localization friendly
1. Accessible
1. Reliable
1. Grammatically Correct

What about concise and precise?




































