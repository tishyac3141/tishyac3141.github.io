---
layout: essay
type: essay
title: "Takeaways from a semester of Software Engineering"
date: 2026-12-16
published: true
labels:
  - Software Engineering
  - Education
---
## Introduction
Over the course of this class, software engineering introduced me to several concepts that I think I'll definitely carry over, beyond just web dev. And it's these concepts that are more important to retain, as "raw" web dev is not much of a skill anymore in that code can easily be written by AI tools. Of course, some of these were reinforcements, as I had already been exposed/applied several of these concepts, but a couple were almost entirely new!

## Design Patterns
I'd never heard of design patterns, as a concrete, named concept. Vaguely, I knew that there were general principles when it came to structuring code that should be followed, but the fact that there are several to choose from was news to me! In essence, these patterns are reusable blueprints that should be referred to when solving recurrent problems. An easy example is let's say we are creating some software which needs to have students. Students all have the same information: Name, ID, major, standing, GPA, etc. This is where following the Prototype Creational Pattern will come in handy. Instead of constructing each student from scratch, we can just have a prototype 'Student' class and clone it for each student, filling in the specific data that differs as opposed to creating entirely new variables every time.
That's just one example, but there are 20-30 different types of design patterns. I thought some of them were kind of obvious (like the example I gave above), but there were several I'd never heard of, like 'Object Pool Design Pattern' or the 'Composite Pattern'. Generally, I think these patterns apply to any code written, not just front-facing, software engineering apps. I want to get all the patterns down, so I can name them or refer to them explicitly, instead of implicitly assuming them or just using them sporadically.

## Coding Standards
Similar to the design patterns above, I also did not know about formal coding standards. I was... kind of like this:

![xkcd: Code Quality](https://imgs.xkcd.com/comics/code_quality.png)

*Credit: [xkcd 1450, "AI-Box Experiment"](https://xkcd.com/1513/)*  

But as it turns out, coding standards and style guides go beyond just how the code looks aesthetically when you read it. Through this class, I realized that coding standards actually help reduce the chances of dumb bugs, and even if there are errors, a clear, repeatable structure helps identify bugs faster. ESLint is a tool we used to fix any syntactical issues we may have, and at first, it felt unnecessary. The code runs! Why does anything else matter?
But it does matter. Especially in today's day and age where cybersecurity is becoming more and more uncertain, every little difference can even become a potential exploit. Variable and function definitions matter. Precision matters. 
So I'll be paying a lot more attention to coding standards, and to the things ESLint points out. We never know which little thing will end up making a big difference. 

## Reinforcing Previously Learned Concepts
A lot of the other concepts we touched on I had already learned and applied extensively. Agile project management was one that I wouldn't have gotten through robotics without. More specifically however, Issue Tracking in Git was a great refresher, as it was more formal in this course. Issue Tracking refers to when several people are working on a project together, how do we track changes across the code base and merge our code effectively. A key part of that is defining clear tasks/todos and then working within our own, isolated environments, before then putting the pieces together. The final project was a great reminder as to why we do things that way, even if merging can be a pain at times.
Functional programming has always been a weakness of mine. The few weeks we spent on it - it definitely became less of a weakness. But because my brain is so incredibly ingrained in object-oriented programming, it's still hard. This course was a great reminder that I have to practice!


## Ethics
Ethics did come up more towards the end of the course, and it's still just as relevant today as it was 10, 15, 20 years ago. Where do we draw the line of developing something that we know could be misused? How much responsibility do we, as software engineers, take on, and how much do we put on our user? Even something as innocent as Google Drive can be misused by malicious people. Does that mean Google Drive should never have been created in the first place? These are big questions that are often at the back of my head, especially with the widepsread use of LLMs. We know for a fact that LLMs are being used for all kinds of purposes, from cancer research to military strikes. Do we suppress innovation? Do we put safeguards? How much do we infringe on privacy in exchange for safety? I wish I had clear answers!

## A note on AI
I did not use any LLM tools for this essay. That's probably also why it reads quite informally.

