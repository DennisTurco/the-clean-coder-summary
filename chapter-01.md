*This chapter is a summary based on “The Clean Coder” by Robert C. Martin. All rights reserved by the original author.*

# Professionalism

## 1. Be careful what you ask for

Professionalism is a loaded term. Certainly it is a badge of honor and pride, but it is also a maker of responsability and accountability. Youy can't take pride and honor in something that you can't be held accountable for.

It's a lot easier to be a nonprofessional.

Profesionalism is all about taking responsability.

## 2. Taking responsability

I learn about taking responsability by suffering through the consequences of not taking it.

## 3. First, do no harm

What harm can a software developer do? From a purely software point of view, he or she can do harm to both the function and structure of the sofware.

### 3.1 Do not harm the function

We harm the function of our software when we create bugs. Therefore, in order to be professional, we must not create bugs.

Of course software is too complex to create without bugs.

The fact that bugs will certainly occur in your code does not mean you aren't responsible for them.
The first thing to practice is apologizing. Apologies are necessary, but insufficient. You cannot simply keep making the same errors over and over. As you mature in your profession, your error rate should rapidly decrease towards the asymptote of zero.

#### 3.1.1 QA should find nothing

Therefore, when you release your software you should expect QA to find no problems. It is unprofessional in the extreme to purposely send code that you know to be faulty to QA.

Releasing code to QA that you don't know works is unprofessional. It violates the "do no harm" rule.

Will QA find bugs? Probably, so get ready to apologize and do something to prevent it from happening again.

#### 3.1.2 You must know it works

How can you know your code works? That's easy. Test it. Test it again. Test ip up. Test it down.
If you spend all your time testing, you'll never get else written. So, automate your tests. Write unit teststhat you can execute on a moment's notice, and run those tests as often as you can.

Am i suggesting 100% test coverage? No, I'm not suggesting it. I'm demanding it. Every single line of code that you write should be tested.
This is a discipline known as Test Driven Developement (TDD).

#### 3.1.3 Automated QA

Your authomated tests should tell you hat the system is very likely to pass QA.

### 3.2 Do not harm to structure

It is the the structure of your code that allows it to be flexible. If you compromise the structure, you compromise the future.
So, you must be able to make changes without exorbitant costs.

Unfortunately, all too many projects become mired in a tar pir of poor structure. Tasks that used to take days begin to take weeks, and then months. Management, desperate to recapture lost momentum, hires more developers to speed things up. But these developers simply add more morass, depending the structure damage and rising the impediment.
But there's a trick to this that far too few software developers follow: if you want your to be flexible, you have to flex it!

The only way to prove that yoour software is easy to change is to make changes to it.
Follow the Boy scout rule: Always check in a module cleaner that when you checked it out. Always make some random act of kindness to the code whenever you see it.

## 4. Work Ethic

Your career is your responsability. It is your employer's responsability to make sure you are marketable.
Professionals spend time caring for their profession.

### 4.1 Know your field

Here is a minimal list of the things that every software professional should be condemned to repeat it:

- Design patterns: You ought to be able to describe all 24 patterns in the GOF book and have a working knowledge of many of the patterns.
- Design principles: You should know the SOLID principles and have a good understanding of the component principles.
- Methods: You should understand XP, Scrum, Lean, Kanban, Waterfall, STructure Analysis and Structured Design.
- Disciplines: You should practice TDD, Objected-Oriented design, STructured Programming, Continous Integration, and Pair Programming.
- Artifacts: You should know how to use: UML, DFDs, Sctucture Charts, Petri Nets, State Transition Diagrams and Tables, flow charts, and decision tables.

### 4.2 Continous learning

The frenetic rate of change in our indestry means that software developers must continue to learn copius quantities just to keep up. Woe to the architects who stop coding they will rapidly find themeself irrelevant. Woe to the programmers who stop learning new languages they will watch the industry passes them by. Woe the develepors who fail to learn new disciplines and techniques thei peers will excel as they descline.

Would you visit a doctor who did not keep current with medical journals?
Would you hire a tax lawyer who did not keep current with the tax laws and precedents?
Why should employers hire developers who don't keep current?

Read books, articles, blogs, tweets. Go to conferences. GO to user gourps.

### 4.3 Practice

Professionals practice. True professionals work hard to keep their skills sharp and ready. Is is not enough to simply do your daily job and call that practice. Doing your daily job is performance, not practice. Practice is when you specifically exercisee your skills outside of the performance of your job for the sole purpose of refininf and enhancing those skills.
Software developers should do practice through kata exercises. A kata usually comes in the form of a simple programming problem to solve. The point of the kata is to train your fingers and your brain.

### 4.4 Collaboration

The second best way to learn is to collaborate with other people. Professional software developers make a special effort to program together. Alone time is also very important.

### 4.5 Mentoring

The best way to learn is to teach $\rightarrow$ benefit of teaching is strongly in favor of the teacher.
Professionals take personal responsability for mentoring juniors.

### 4.6 Know your Domain

It is responsability of every software professional to understand the domain of the solutions they are programming. If you are writing an accounting system, you should know the accounting field.

When starting a prject in a new domain, read a book or two on the topic.

It is the worst kind of unprofessional behavoiur to simply code from a spec without understanding why that spec makes sense to the business.

### 4.7 Identify with employer/customer

Your employer's problems are your problems. You need to understand what those problems are and work toward the best solutions.

### 4.8 Humilty

Programming is an act of creation. When we write code we are creating something out of nothing. And so, **programming is an act of supreme arrogance**.

Professionals know they are arrogant and are not falsely humble. A professional is not timid.

But a professional also knows that there will be times when he will fail.
So, he will not demand another for making a mistake, because he knows he may be the next to fail.
A professional understand his supreme arrogance, and that the fates will eventually notice and level their aim.
